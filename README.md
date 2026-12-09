# mod_socache_lshmcb
Apache mod_socache_shmcb with a few changes

- Correct report of used cache percentage (via mod_status)
- Larger total cache, up to 256*4GB
- Unit suffix letter when setting size (k, m, g)
- Reads do not modify the cache (no expiration), double check result for better lock-free reads
