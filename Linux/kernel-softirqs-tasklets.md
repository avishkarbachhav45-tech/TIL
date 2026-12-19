# Linux Kernel Softirqs and Tasklets

- Softirqs are a Linux kernel mechanism for handling deferred work outside hardware interrupt context.
- They allow kernel operations to execute with interrupts enabled.
- Tasklets are built on top of softirqs and provide a simpler interface for deferred processing.
- Both mechanisms help reduce the amount of work performed inside hardware interrupt handlers.