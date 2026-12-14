# The mod_socache_shmcb missing manual

## Introduction

The name "shmcb" stands for "SHared Memory cache with Circular Buffers".  
mod_socache_shmcb is a shared object cache backend for Apache HTTP Server which uses
circular shared memory buffers to store data. It can be used by other modules,
the most common use case being to store SSL session data for mod_ssl. It is also used
by mod_authn_socache to cache authentication data and by mod_cache_socache to cache
HTTP responses. There is very little available documentation for it's usage, this manual aims to 
provide a better overview of the module use.

## Configuration and Usage

**SHMCB is not thead safe. Any use, especially storing data, must be done inside of a global mutex lock.
This reponsibility is left to the the module that uses the shmcb cache**

As a socache provider, the module is configured using a string that starts with "shmcb:" 
followed by a number of parameters that depend on the backend. Where does the configuration
string appears depends on the module that uses the socache provider. For example, mod_ssl 
uses the SSLSessionCache directive to configure the cache backend.

For SHMCB, the string is of the form:
```shmcb:filename(size)```
Where:
filename is the name of the file that will be used to create the shared memory segment. 
This file must be writable by the user that runs the Apache HTTP Server. It might not be
needed or used on all platforms.
The total size is enclosed in parantheses, and is the size of the shared memory segment in bytes.
The default size is 512kB. The maximum segment size is 4GB-1 bytes.

There is also a second form of adjusting the internal parameters of a socache, in the form of 
hints. The socache hints are three numerical values:
- Average ID length: The average length of the keys that will be used for the cache
- Average object length: The average length of the data that will be stored in the cache
- Expiry interval: Time beween cleanup runs

For shmcb, the expiry interval is ignored. Default average ID length is 30 bytes and the 
default average object length is 150 bytes. If the size of the keys and objects is variable
it is better to **underestimate the size a little** than to overestimate it. This will result in 
having the object storage space being the limiting factor, as opposed to the number of maximum 
entries. Yet the index space is also part of the memory segment, competing with the object 
storage space. The current status of the cache, which usually can be reported using mod_status, will
show the usage of the cache and the index, and can be used to determine if the hints need to be
adjusted.

SHMCB uses a single shared memory segment for all the keys and values stored, as well as
circular indices to entries. The total number of entries (index space) is calculated by 
dividing the size of the shared memory segment by the sum of the average ID length and average 
object length. The next step is to calculate the number of circular buffers (subcaches), which 
is always a power of two, in such a way that the number of entries per subcache is more than 
twice the number of subcaches, with a maximum of 256 subcaches.
The subcaches are used to limit the number of entries that need to be checked for a specific
key, similar to a hash table. However, SHMCB does not use a hash function to determine the 
subcache for a specific key, but rather uses the bottom bits of the first byte of the key.
It is thus **very important** to ensure that the values of the first byte of the key are 
well distributed, otherwise the memory will not be used efficiently. This can be done by 
computing a hash of the desired key and prepend one byte of the hash to the key.

SHMCB does not actively maintain the cache. Entries are only removed or expired when a new 
entry is added to the cache and there is no space left for it. Retrieving an entry can also 
cause expiration of other entries. These operations are done in a single subcache, the one
correponding to the key of the entry being added or retrieved.

Socache also provide a mechanism to iterate over all the entries in the whole cache (not subcache).
The implementation of this iteration in SHMCB is not very efficient and should be avoided, 
as in needs to copy each valid key and entry in a temporary buffer, which is then returned 
to the caller.

When storing an entry in the cache, the expiration time has to be set. **A stored entry will 
only be retried if it has not expired yet.** This does not mean that the space used by the entry
will be available immediately, since entries are only writtent at the end of the subcache.
If a subcache is full, the oldest entries will be forced out of the cache, even if not expired yet.
This is a per-subcache operation, it does not matter if other subcaches have space available.

While SHMCB is not thread safe, it will not crash if reading is done without locking.
While this operation will be faster, it is possible that the data read this way is corrupted, 
and should be checked by external means.
Writing without locking will almost certainly corrupt the data in the cache, and should be 
avoided at all costs.

## Status reporting

The socache API provides a mechanism for backends to report their status in HTML format. This 
can be used by mod_status to report the status of the cache. It is up to the module that uses
the socache backend to call the socache status function as part of its own status reporting.
The status of SHMCB is reported like this:

```
cache type: SHMCB, shared memory: 512000 bytes, current entries: 364
subcaches: 32, indexes per subcache: 88
time left on oldest entries' objects: avg: 27 seconds, (range: 1...119)
index usage: 12%, cache usage: 15%
total entries stored since starting: 11302
total entries replaced since starting: 0
total entries expired since starting: 10938
total (pre-expiry) entries scrolled out of the cache: 0
total retrieves since starting: 0 hit, 0 miss
total removes since starting: 0 hit, 9 miss
```

The report format is somewhat self-explanatory, but here are some notes:  

- The number of entries that can be store is the number of subcaches multiplied by the number 
of indexes per subcache. This is the total index space.
Index usage is the percent of the total index space that is currently used. It should be 
slightly lower than the cache usage, which is the percent of the total storage space that is 
currently used. Otherwise the index space will be exhaused while there is still storage space
available.

- There is currently a bug in reporting the cache usage percentage when the size of the 
cache is about 200MB or larger, it will show an incorect value due to integer overflow.

- The status call also expires entries before reporting, so it is not very lightweight. It is 
thus not recommended to call it too often, especially when the cache is large. It should also be
called while holding the global mutex lock.
