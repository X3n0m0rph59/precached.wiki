_Preliminary draft_

# Simple intro to precached

Precached is a Linux daemon, that tries to optimize system performance by loading files into the page cache, _before_ they are needed.

## What precached is **not**

#### Not like squid proxy cache

Won't hand out files from some kind of cache. This is handled by the kernel.

## What precached **is**

More like a bookkeeper. It _tracks the use of files_ on your system, and loads them _before_ they are needed.

> Free memory is wasted memory

#### Just a fancy page cache manager

Precached

## `mlock()` my desktop working set

The so called "desktop working set" consists of binaries and data files, that are used by your desktop environment.
If one could tell the OS kernel to not evict these pages, the system would not be sluggish any more, e.g.: after a backup cronjob ran.

## Readahead into page cache without `mlock()`
* Explain circumstances...
