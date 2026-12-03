# Linux File Descriptors

- A file descriptor is a non-negative integer used by Linux to identify an open file or I/O resource.
- Every process normally has three standard file descriptors: 0 (stdin), 1 (stdout), and 2 (stderr).
- System calls like `open()`, `read()`, `write()`, and `close()` operate using file descriptors.
- File descriptors allow processes to interact with files, pipes, sockets, and other I/O resources.