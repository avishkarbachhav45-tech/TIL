# Linux Capabilities

- Linux Capabilities divide traditional root privileges into smaller, independent permissions.
- They allow processes to perform specific privileged operations without granting full root access.
- `CAP_NET_ADMIN` allows network-related administration, while `CAP_SYS_ADMIN` provides various system administration privileges.
- Commands like `getcap` and `setcap` help inspect and assign capabilities to executable files.