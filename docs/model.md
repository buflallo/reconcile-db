## Reconcile-DB model

### Desired-state record

| Field | What it means | Who writes it | Example value |
|---|---|---|---|
| `database_id` | Identifies the database this desired state belongs to. | API | `"db-123"` |
| `generation` | Edit counter for the requested state; the API increments it on every edit made by the user. The user does not provide this value. | API | `1` |
| `engine_version` | The requested database engine version. | User | `"16"` |
| `replicas` | The requested number of database replicas. | User | `3` |
| `storage` | The requested storage capacity in GB. | User | `100` |

### Actual-state record

| Field | What it means | Who writes it | Example value |
|---|---|---|---|
| `database_id` | Identifies this actual state belongs to. | Reconciler (from the provider's report) | `"db-123"` |
| `engine_version` | The observed database engine version. | Reconciler (from the provider's report) | `"16"` |
| `replicas` | The observed number of database replicas. | Reconciler (from the provider's report) | `3` |
| `spec_size` | The size requested by the specification. | Reconciler (from the provider's report) | `100` |
| `volume_requested_size` | The size requested from the provider for the volume. | Reconciler (from the provider's report) | `100` |
| `volume_real_capacity` | The volume capacity actually provided. | Reconciler (from the provider's report) | `100` |
| `resizing` | Whether the volume resize is still in progress. | Reconciler (from the provider's report) | `false` |
| `filesystem_pending` | Whether the filesystem grow is still pending. | Reconciler (from the provider's report) | `false` |
| `primary_ready` | Whether the primary is ready to serve. | Reconciler (from the provider's report) | `true` |
| `observed_at` | When this actual state was observed. | Reconciler (from the provider's report) | `"2023-01-01T00:00:00Z"` |
| `read_status` | Whether the observation succeeded; `UNKNOWN` means the read failed and the other actual-state values must not be used to mutate state. | Reconciler | `"KNOWN"` or `"UNKNOWN"` |

### Operation record

| Field | What it means | Who writes it | Example value |
|---|---|---|---|
| `operation_id` | Identifies this operation. | Reconciler | `"op-456"` |
| `database_id` | Identifies the database this operation belongs to. | Reconciler | `"db-123"` |
| `operation` | The change being attempted. | Reconciler | `"create"` |
| `desired_state_generation` | The desired-state generation targeted by this operation. | Reconciler | `1` |
| `status` | The operation status. | Reconciler | `"RUNNING"` |
| `started_at` | When the operation started. | Reconciler | `"2023-01-01T00:00:00Z"` |
| `deadline` | When the operation must be considered stalled. | Reconciler | `"2023-01-01T00:10:00Z"` |
| `attempts` | How many attempts have been made. | Reconciler | `1` |
| `last_error` | The most recent error, if any. | Reconciler | `null` |
| `observed_state` | Evidence of what was observed if the operation stalled. | Reconciler | `{...}` |
| `observed_at` | When the stalled evidence was collected. | Reconciler | `"2023-01-01T00:10:00Z"` |

### Database record

| Field | What it means | Who writes it | Example value |
|---|---|---|---|
| `database_id` | Identifies the database record. | Reconciler | `"db-123"` |
| `phase` | The database lifecycle phase. | Reconciler | `"RUNNING"` |
| `current_operation` | The ID of the operation currently being reconciled, if any. | Reconciler | `"op-456"` |
| `lease` | The lease held while the current operation is being reconciled. | Reconciler | `{...}` |
| `primary_unready_since` | When a known observation first found the primary not ready; cleared when a known observation finds it ready. | Reconciler | `"2023-01-01T00:00:00Z"` or `null` |

## Operation statuses

- Statuses: RUNNING, FAILED, SUCCEEDED, STALLED, STALE
- Allowed moves: RUNNING -> FAILED, RUNNING -> SUCCEEDED, RUNNING -> STALLED, RUNNING -> STALE
- A permanent provider error transitions an operation to `FAILED`; a passed deadline transitions it to `STALLED`. `attempts` counts retries of provider calls within the same operation after transient errors; a retry after an operation finishes is a new operation.
- An operation whose deadline has passed ends in `STALLED`; it records evidence of what was observed and when. A newer desired-state version makes an in-progress operation `STALE`; reconciliation for the newer version uses a new operation. The old operation must be transitioned to `STALE` before the newer operation is treated as the current operation.
- Never-allowed moves, and why: FAILED -> RUNNING, SUCCEEDED -> RUNNING, SUCCEEDED -> FAILED, FAILED -> SUCCEEDED, STALLED -> RUNNING, STALLED -> FAILED, STALLED -> SUCCEEDED, STALE -> RUNNING, STALE -> FAILED, STALE -> SUCCEEDED (a finished outcome cannot be rewritten; a retry is a new operation, and the old record remains as history)

## The lease

- The lease is held by the database record for the operation currently being reconciled.
- Required fields are `holder_id`, identifying the reconciler; `acquired_at`, recording when the lease was acquired; and `expires_at`, defining when the lease may be reclaimed.
- The reconciler writes these lease fields, renews the lease by updating `expires_at`, and releases it when the operation completes or fails.
- The lease is also released when an operation ends in `STALLED` or `STALE`; if the worker crashes, the lease expires without being released.

## Database phases

- Phases:
  - CREATING: The database is being created.
  - RUNNING: The database is running and available.
  - UPDATING: The database is being updated.
  - DELETING: The database is being deleted.
  - FAILED: The database has failed and is not available.
  - DELETED: The database has been successfully deleted and no longer exists.
- Allowed moves: CREATING -> RUNNING, CREATING -> FAILED, RUNNING -> UPDATING, UPDATING -> RUNNING, UPDATING -> FAILED, RUNNING -> DELETING, DELETING -> DELETED, DELETING -> FAILED, FAILED -> RUNNING, FAILED -> DELETING.
- A database becomes `FAILED` when a successful (`read_status` is `KNOWN`) actual-state observation shows `primary_ready` is false continuously for more than 10 minutes, tracked by `primary_unready_since`. A failed operation alone does not make the database `FAILED`; the reconciler must observe this condition. If the read is `UNKNOWN`, it must not change the phase. After a healthy known observation, `FAILED -> RUNNING` is allowed because the database has recovered and is available again; `primary_unready_since` is cleared.
- `current_operation` and `phase` must agree and are written together in one transaction: a running create, update, or delete operation sets the phase to `CREATING`, `UPDATING`, or `DELETING`, respectively. `RUNNING` has no running operation targeting the current desired generation, and `FAILED` and `DELETED` have no current operation. Thus `UPDATING` does not merely mean that some operation is running. `current_operation` stores only the operation ID; the operation record stores the details.
- Never-allowed moves, and why: RUNNING -> CREATING, UPDATING -> CREATING, DELETING -> CREATING, FAILED -> CREATING, DELETED -> any phase (a deleted database must be recreated as a new database).
- Why a failed operation does not make a failed database: A failed operation indicates that an attempt to change the database's state has failed, but the database itself may still be in a valid state.

## What “done” means

- Done-test, stated using the desired-state record, actual-state record, and database record:
  - If the user edits the desired state while an operation for an older version is running, that old operation is first transitioned to `STALE`; it is not allowed to remain `RUNNING` while the newer version is reconciled.
  - The database is done only when the actual read is `KNOWN`; actual `replicas` equals desired `replicas`; actual `engine_version` equals desired `engine_version`; actual `volume_real_capacity` is greater than or equal to desired `storage`; `resizing` and `filesystem_pending` are false; and `primary_ready` is true. In addition, every operation for the database targeting an older generation is no longer `RUNNING`, and no `RUNNING` current operation targets the desired state's current `generation`. An `UNKNOWN` read can never declare the database done.
  - Each desired-state edit causes the API to increment `generation`. An operation records the generation it targets in `desired_state_generation`, so a newer edit makes any in-progress operation `STALE`; reconciliation against the newer generation uses a new operation.
