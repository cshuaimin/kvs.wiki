The following are mainly reading notes for [Lockfree Algorithms](http://www.1024cores.net/home/lock-free-algorithms):

1. No mutexes on fast-paths.
2. Make logically read-only accesses physically read-only. Locking a reader-writer lock for read access does write to it's internal shared state.
3. No writes to a centralized shared state on fast-paths. Even using atomic RMWs.
4. Eliminate mutual exclusion between readers and writers.
5. Pay attention to cache line & false sharing.