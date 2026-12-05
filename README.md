# Adhyot Singh

Systems engineering, machine learning and algorithms, based in Madison, WI.
I like problems where performance and correctness both matter: filesystems, storage, concurrency, and the measurement needed to trust the results.

Website: [adhyotsingh.com](https://adhyotsingh.com)

## Projects

- [**stratumfs**](https://github.com/AdhyotSingh/stratumfs) - a log-structured FUSE filesystem in C11 for Linux.
  Each mutating request is published atomically with a single COMMIT append, recovery finds the last committed state after a crash without replaying history, and uncertain write outcomes are checked instead of guessed.
  Caching cut median random-read latency by about 75%, and extent lookup went from O(E) to O(log E).
- [**relaybench**](https://github.com/AdhyotSingh/relaybench) - a reproducible Linux IPC benchmarking lab in C11 and Python that compares pipes, Unix sockets and shared memory.
  Across 7.11M timed round trips from 495 validated runs, CPU placement alone raised small-message latency by up to 10.8x, and one buffer-size change made a 73x difference.

## Focus areas

Operating systems · Filesystems and storage · Performance engineering · Concurrency · Machine learning · Algorithms
