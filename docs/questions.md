1. When several fields differ, which step comes first, and why?
2. How do you tell an operation that’s still running from one that was lost?

   Two independent signals answer this. The **lease** (`expires_at`) tells me whether the *worker* is alive. The **deadline** tells me whether the *work* is overdue. Neither one tells me what the provider actually did. Only a fresh `KNOWN` observation does that. So an operation is "lost" when its worker is gone and nobody has picked it up. Even then it isn't dead: the provider may still be doing the work. It is only declared `STALLED` once the deadline has passed.

   | Lease | Deadline | What I conclude | What I do next |
   |---|---|---|---|
   | Valid | Not passed | The operation is in flight and its worker is alive. | Keep observing, renew `expires_at`, and retry transient errors (`attempts` goes up, same `operation_id`). |
   | Valid | Passed | The worker is alive but the work is overdue, so the operation is `STALLED`, whatever the cause. | Take a fresh observation and write `STALLED` with `observed_state` and `observed_at` as evidence. In one transaction, release the lease, clear `current_operation`, and set `phase` back to `RUNNING` (for an update). |
   | Expired | Not passed | The worker is lost, but the operation isn't. The provider may still be working and the deadline hasn't passed. The lease is now reclaimable. | A different worker acquires the lease (new `holder_id`, `acquired_at`, `expires_at`) and observes. If the read is `KNOWN` and the done-test passes, the operation becomes `SUCCEEDED` and the lease and `current_operation` are cleared in the same transaction. If the work isn't finished, it stays `RUNNING` and the worker resumes it, re-sending with the same `operation_id` if needed. If the read is `UNKNOWN`, it concludes nothing and waits. |
   | Expired | Passed | The worker is lost and the work is overdue. This can happen: if nobody picks it up until after the deadline, both conditions are true when a worker arrives. | The same as row 3 up to acquiring the lease and observing. Then, as in row 2, write `STALLED` with the evidence, release the lease, clear `current_operation`, and set `phase` to `RUNNING`. |

   **Open question about the model.** What if the provider shows the work finished by the time a worker handles row 4? The model says an operation past its deadline ends in `STALLED`, and `STALLED -> SUCCEEDED` is never allowed. So I'd record `STALLED`, with the finished state as evidence. The database-level done-test only compares desired and actual state, so the database is done anyway and no new operation is needed. The model doesn't say this explicitly, so it's worth confirming.

3. For “is an operation in flight?”, which is the truth: your store or the
   provider?
   For "is an operation in flight?", the store is the truth about what we're trying to do. The provider is the truth about what actually exists. "In flight" means the store has a RUNNING operation for the current generation, and you confirm it against a fresh, KNOWN provider observation. If the read is UNKNOWN, you don't conclude anything from the provider. You fall back on the store (lease and deadline) and wait.
4. What do you write before a provider call, and what after? What if you crash
   between the two?
   **Before.** In one transaction, I create the operation record: a newly generated `operation_id`, `database_id`, the `operation`, `desired_state_generation`, `status = RUNNING`, `started_at`, `deadline` and `attempts`. In the same transaction I update the database record: `current_operation` points at the new id, `phase` moves to match (for example `UPDATING`), and the lease (`holder_id`, `acquired_at`, `expires_at`) is set. Only then do I call the provider, passing the `operation_id`. The gap between the store write and the provider call can't be closed, since they're two separate systems. So I don't try to close it. I make a repeated call harmless: the provider recognises an `operation_id` it has already seen and returns the original result instead of applying the change again.

   **After.** The result decides what I write:
   - *Success:* the operation stays `RUNNING`. The provider only accepted it. It becomes `SUCCEEDED` later, when a `KNOWN` observation passes the done-test.
   - *Transient error:* `attempts` goes up, `last_error` is updated, and the status stays `RUNNING`.
   - *Permanent error:* the status becomes `FAILED` and `last_error` is set. In the same transaction, the lease is released, `current_operation` is cleared and the phase goes back to `RUNNING` (for an update).

   **Crash between the two.** The store shows a `RUNNING` operation with no recorded outcome, and I can't tell whether the provider call happened. Once a worker holds the lease and the operation still targets the current `generation`, it re-sends the call with the **same** `operation_id`. If the provider already applied it, it returns the original result. Otherwise it applies the change now. Either way there's exactly one change. A new id is only created for a new operation, never for a retry. If the operation's generation is older than the desired one, it becomes `STALE` and isn't re-sent.


5. What happens if a lease expires while its worker is still working?
The expired lease can be taken by another worker, so for a while two workers both believe they own the operation. The old worker must not be able to do damage when it wakes up. Every write it makes, whether it's updating the operation, changing the phase, or releasing the lease, carries its holder_id and is applied by the store as a single conditional write, only if that holder_id still holds the lease. If the lease has been taken over, the write affects zero rows and the old worker stops. This is fencing. The check is atomic with the write, and it uses the store's clock, since the paused worker can't trust its own. The store can't stop the old worker's provider call, so that's covered by idempotency: the call carries the same operation_id, and a repeat does nothing extra.


6. When exactly does an operation become `STALLED`, and what evidence do you
   record?
When its status is RUNNING and its deadline has passed. It's the only allowed route to STALLED (RUNNING -> STALLED), and it can't be undone, so the operation is never reopened. I collect a fresh provider observation and record it on the operation: observed_state is what I saw, and observed_at is when I saw it. That evidence lets a later reader see what the system believed at the moment I gave up. In the same transaction I release the lease, clear current_operation, and move the phase back to RUNNING (for an update). A stalled operation doesn't make the database FAILED. Only the primary-unready rule does that.

Open question: if the deadline has passed but every read is UNKNOWN, the model forbids changing the phase on an UNKNOWN read, yet stalling requires it. It's unclear whether to stall with "unknown" as the evidence or to keep waiting.
