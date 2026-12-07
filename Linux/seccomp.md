# Linux Seccomp (Secure Computing Mode)

- Seccomp is a Linux kernel security feature that restricts the system calls a process can execute.
- It helps reduce the attack surface by limiting unnecessary system call access.
- Seccomp filters can allow, block, or control specific system calls.
- Containers use seccomp profiles to restrict potentially dangerous system calls and improve isolation.