# Learning without an automatic pass

The caller has already explained why a queue must avoid duplicate entries.

**Agent** — Two workers submit the same job at the same time. What happens?

**Developer** — One copy gets queued.

**Agent** — Walk me through how you reached that prediction.

**Developer** — I don't know. Please explain.

**Agent** — A shared lock covers both the lookup and insertion. The second worker can inspect the queue only after the first leaves that section. It then finds the existing job ID and returns.

Imagine a refactor that moves the lookup outside the lock. What sequence could follow?

**Developer** — Both workers could see an empty queue before either appends. Even if the writes happen one at a time, they could both insert the same job.

**Agent** — That demonstrates the concurrency risk. This point now passes.
