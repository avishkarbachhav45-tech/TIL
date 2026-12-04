# Linux File Locks

- File locking controls access to files when multiple processes try to modify them simultaneously.
- Advisory locks require cooperating processes to follow the locking rules.
- Mandatory locking enforces restrictions on file access under specific filesystem and system conditions.
- The `flock()` and `fcntl()` system calls provide mechanisms for file locking in Linux.