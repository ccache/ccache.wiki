Ccache 4.4+ (not yet released) has support for using the Redis protocol to communicate with a server for the purpose of sharing cache results with others. This page contains hints on how to set up such a server for use with ccache.

See the [secondary storage backends](https://ccache.dev/manual/latest.html#_secondary_storage_backends) section in the ccache manual for details on how to configure ccache.

See also [HTTP storage](https://github.com/ccache/ccache/wiki/HTTP-storage).

## Table of contents

[**Redis**](#redis)\
[Twemproxy](#twemproxy)\
[**RocksDB**](#rocksdb)\
[SSDB](#ssdb)\
[Tendis](#tendis)\
[Ardb](#ardb)\
[Kvrocks](#kvrocks)\
[RocksDB-Server](#rocksdb-server)\
[**DynomiteDB**](#dynomitedb)

## Redis

[Redis](https://redis.io) is an open source data store server that can be used as an [LRU cache](https://redis.io/topics/lru-cache) for secondary ccache storage.

1. Add something like this to the Redis configuration:

   ```cfg
   # Allow up to 10 GB of cache:
   maxmemory 10G
   # Configure LRU (least recently used) eviction:
   maxmemory-policy allkeys-lru
   ```

2. Add `secondary_storage = redis://YOUR_SERVER` to your ccache configuration (or set `CCACHE_SECONDARY_STORAGE=redis://YOUR_SERVER` if you're using environment variables).

**NOTE**: Since Redis is an in-memory database it may not be a good idea to use it for large caches unless you set up a cluster (see below).

### Twemproxy

There is no support in ccache for Redis Cluster, so you would have to use a proxy like "nutcracker": <https://github.com/twitter/twemproxy>

It allows for using simpler cluster strategies such as **partioning**, rather than **replicating**. See https://redis.io/topics/partitioning for details.

```yaml
  pool:
    listen: 127.0.0.1:6379
    preconnect: true
    redis: true
    servers:
    - 1.2.3.4:6379:1 server1
    - 5.6.7.8:6379:1 server2
```

With this nutcracker.yml, connections to localhost (127.0.0.1) will be forwarded to server1 (1.2.3.4) and server2 (5.6.7.8).

The weight can be either 1 for all servers (even distribution), or the allocated memory for each in case of different sizes.

**TODO**: Maybe write some recommendation about [persistence](https://redis.io/topics/persistence)?

  * No persistence
  * RDB (Redis Database): Snapshotting
  * AOF (Append Only File): Journalling
  * RDB + AOF

While Redis offers these persistence options for disaster recovery (backup), it is still an in-memory database server.

There are _other_ servers compatible with the Redis protocol, that allows keeping the persisted data on disk as well.

One of these is [Redis Enterprise](https://redislabs.com/redis-enterprise-software/) from Redis Labs, but it (Redis on Flash) is **not** available in Open Source Redis.

https://docs.redislabs.com/latest/rs/concepts/memory-architecture/redis-flash/

Another server is [KeyDB](https://keydb.dev), which has a similar separation of KeyDB Enterprise (Flash) and KeyDB Open Source.

https://docs.keydb.dev/docs/enterprise-flash

## RocksDB

[RocksDB](https://rocksdb.org/) is an embeddable persistent key-value store for fast storage, such as Flash (or NVMe SSD).

https://engineering.fb.com/2013/11/21/core-data/under-the-hood-building-and-open-sourcing-rocksdb/

It can be used as the local disk storage for cache, for a Redis-compatible database server (like above).

This allows keeping a cache on disk (SSD) that is larger than the amount of available memory (RAM).

Some available Open Source servers are:

### SSDB

Storage: LevelDB (RocksDB available)

**TODO**

Homepage: https://ssdb.io

GitHub: https://github.com/ideawu/ssdb

### Tendis

Storage: RocksDB

**TODO**

GitHub: https://github.com/Tencent/Tendis

### Ardb

Storage: RocksDB (others available)

**TODO**

GitHub: https://github.com/yinqiwen/ardb

### KvRocks

Storage: RocksDB

**TODO**

GitHub: https://github.com/KvrocksLabs/kvrocks

### RocksDB-Server

Storage: RocksDB

**TODO**

GitHub: https://github.com/tidwall/rocksdb-server

---

High availability and cross-datacenter replication:

### DynomiteDB

Storage: Redis (any of the above)

**TODO**

Homepage: http://www.dynomitedb.com/

GitHub: https://github.com/Netflix/dynomite
