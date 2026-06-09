|Topic|Key concepts|Reading|Hands-on / exercise|Status|
|---|---|---|---|---|
|Mental model|Threads vs processes vs async, shared memory vs message passing|Goetz ch. 1-2 (or Herlihy intro)|Write same task 3 ways: thread, process, asyncio|Not started|
|Locks & atomics|Mutex, spinlock, RW lock, compare-and-swap, memory ordering basics|Goetz ch. 3-4|Cause a race condition on purpose, then fix it with a lock|Not started|
|Higher-level primitives|Semaphore, condvar, barrier, latch, futures/promises|Goetz ch. 5|Implement bounded blocking queue from scratch|Not started|
|Concurrent data structures & thread pools|ConcurrentHashMap, lock-free queues (concept), executor pools|Goetz ch. 6, 8|Build a simple thread pool with N workers + a job queue|Not started|
|Async / event loops|Event loop internals, callbacks vs promises vs async/await, I/O-bound vs CPU-bound|Python asyncio docs OR Node event loop article|Rewrite a thread-based task using async/await|Not started|
|Distributed concurrency intro|Race conditions across machines, idempotency, optimistic vs pessimistic locking, distributed locks|Martin Kleppmann "How to do distributed locking" blog post|Sketch out: how would you handle 2 servers incrementing a counter?|Not started|

## Progress

- [ ] Mental model
- [ ] Locks & atomics
- [ ] Higher-level primitives
- [ ] Concurrent data structures & thread pools
- [ ] Async / event loops
- [ ] Distributed concurrency intro