
|     Topic                       |      Key concepts                                                            |         Reading            |      Hands-on / exercise                                                  |Status       |            
| ------------------------------- | ---------------------------------------------------------------------------- | -------------------------- | ------------------------------------------------------------------------- | ----------- |
| Processes vs threads            | Address space, fork/exec, context switch, when to use each                   | OSTEP ch. 4-6              | Write small fork() example in C or use subprocess in Python               | Not started |
| CPU scheduling                  | Round-robin, priority, MLFQ — tradeoffs not algorithms                       | OSTEP ch. 7-8              | Look at how your OS scheduler works (nice values, ps)                     | Not started |
| Memory management               | Virtual memory, paging, TLB, page faults                                     | OSTEP ch. 13-16, 18-19     | Run a program with /usr/bin/time -v, look at page faults                  | Not started |
| Concurrency primitives          | Mutex, semaphore, condition variable                                         | OSTEP ch. 26-29            | Implement bounded buffer with mutex+condvar in your language              | Not started |
| Deadlock & classic problems     | Dining philosophers, producer-consumer, readers-writers, deadlock conditions | OSTEP ch. 32               | Write a producer-consumer with explicit lock ordering                     | Not started |
| Filesystems & I/O               | Inodes, blocks, buffered vs direct I/O, page cache                           | OSTEP ch. 36, 39-40        | strace a simple file read — observe syscalls                              | Not started |
| Syscalls & user/kernel boundary | What happens on read()/malloc(), kernel mode vs user mode                    | OSTEP ch. 2 + LWN articles | strace ls — read the output                                               | Not started |
| Review + integration            | Connect concepts back to interview Qs (why is this slow?)                    | Re-read your own notes     | Mock OS Q: "explain what happens when you type a URL" through the OS lens | Not started |



## Progress

- [ ] Processes vs threads 
- [ ] CPU scheduling 
- [ ] Memory management
- [ ] Concurrency primitives
- [ ] Deadlock & classic problems
- [ ] Filesystems & I/O
- [ ] Syscalls & user/kernel boundary
- [ ] Review + integration