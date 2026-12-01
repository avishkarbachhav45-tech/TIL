# Linux Filesystem Journaling

- Filesystem journaling records changes before they are applied to the filesystem.
- It helps recover filesystem consistency after unexpected shutdowns or crashes.
- Journaling reduces the risk of filesystem corruption during incomplete write operations.
- Filesystems like ext4 use journaling to improve reliability and recovery.