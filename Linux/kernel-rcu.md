# Linux Kernel RCU (Read-Copy-Update)

- RCU is a synchronization mechanism used in the Linux kernel for efficient concurrent access to shared data.
- It allows multiple readers to access data without using traditional locks.
- Writers create updated copies of data and safely replace the old versions.
- RCU helps improve performance in read-heavy workloads by reducing lock contention.