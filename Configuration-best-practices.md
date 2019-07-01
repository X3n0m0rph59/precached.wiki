# Configuration best practices

_Preliminary draft_

## Memory Thresholds
These values determine how precached behaves under certain conditions, e.g.: memory pressure induced by other processes.

### `available_mem_critical_threshold`
If the amount (percentage) of system memory in use is greater than `available_mem_critical_threshold`, then aggressively free memory again, until we reach `available_mem_lower_threshold`.

Internally this currently uses the same code path, as the "system is swapping" code.

### `available_mem_upper_threshold`
Fill up to this amount (percentage) of memory, then pause offline-prefetching.

### `available_mem_lower_threshold`
Fall back to this amount (percentage), in case we detect swapping or `available_mem_critical_threshold` was reached.
