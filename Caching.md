# Design

DRAM Cache for NVRAM Data - 
+ DRAM cache with limited size for increasing NVRAM data access speed.
+ LRU cache.
+ Use CacheChunk class to manage NVRAM space allocated by backend. CacheChunk does not expose raw pointer. Instead, all access is done through SetContent/GetContent. CacheChunk will fulfill access requests accord to caching status internally.
