# Provider contract

| Worker killed after line | Store contains | Provider's requested size / real capacity | Worker memory lost |
|---|---|---|---|
| 1 worker commits operation RUNNING to its store | RUNNING  | old state / old state | nothing lost |
| 2 worker calls provider: storage = 200 | RUNNING | old state / old state (provider independently of the worker might pass to next line) | the worker's knowledge that it sent the request |
| 3 provider commits 200 to its own storage | RUNNING | 200/ old state | the worker's knowledge that it sent the request |
| 4 worker receives the reply | RUNNING | 200 / old state | the worker's knowledge that it sent the request and that the provider accepted it |

a fresh worker starts and reads the store, it can't tell apart any of the rows 1 to 4.

G1. The provider must be a decoupled service of the worker, meaning different processes, and different stores. Otherwise the crash when the provider accepted the changes request, but the store (not notified yet) does not know the provider accepted the changes, could never happen, and my crash tests would prove nothing.


G2. the provider guarantees to progress on its own schedule, regardless of the worker. Reading it doesn't affect the provider's state. If this were false, the crash at every step couldn't prove anything, and running a pass twice without changing anything in the provider world, couldn't be tested.



Q3. The worker calls `storage = 200`. Which outcomes can the worker see from that one call, and what can it conclude about the provider in each?

| Outcome the worker sees | What the worker can conclude about the provider |
|---|---|
| 202 accepted | the provider has accepted the request and it doesn't answer whether the request completed |
| 400 bad request | the provider has rejected the request, retrying the same request won't help |
| 503 Service Unavailable | the provider can't process the request, the worker must retry later |
| didn't received a response after a timeout | could be any of these: the request is slow, request was lost and never arrived, the response is slow, and the response may be lost, we can't tell which one it is, so the worker can't tell whether the request took effect |
| 500 Internal Server Error | the provider is experiencing an internal error, the provider rolls back any partial change before replying, so the request did not take effect |
| 401 Unauthorized | the provider requires authentication, the worker must provide valid credentials, it might refresh the token before retrying, the request did not take effect |

when timeout, we can't tell if the request did the mutation on the provider or not

G3. The provider rolls back any partial change before returning a 500. If this were false, we can't tell if any mutations happened on the provider side, either partially or complete, so we can't conclude a safe retry.
