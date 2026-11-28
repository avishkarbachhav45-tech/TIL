# Linux NUMA (Non-Uniform Memory Access)

- NUMA is a memory architecture where memory access time depends on the memory's location relative to a CPU.
- Linux NUMA manages CPU and memory placement across multiple NUMA nodes.
- NUMA-aware applications can improve performance by accessing memory closer to the CPUs they use.
- Commands like `numactl` and `numastat` help inspect and manage NUMA-related behavior.