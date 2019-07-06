_Preliminary draft_

## Memory Thresholds
These values determine how precached behaves under certain conditions, e.g.: memory pressure induced by other processes.

### `available_mem_critical_threshold`
If the amount (percentage) of system memory in use is greater than `available_mem_critical_threshold`, then aggressively free memory again, until we reach `available_mem_lower_threshold`.

### `available_mem_upper_threshold`
Fill up to this amount (percentage) of memory, then pause offline-prefetching.

### `available_mem_lower_threshold`
Fall back to this amount (percentage), in case `available_mem_critical_threshold` was reached.
If the amount (percentage) of system memory in use is below `available_mem_lower_threshold`, initiate offline prefetching.
