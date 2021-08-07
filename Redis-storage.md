Ccache 4.4+ (not yet released) has support for using the Redis protocol to communicate with a server for the purpose of sharing cache results with others. This page contains hints on how to set up such a server for use with ccache.

See the _[Secondary storage backends](https://ccache.dev/manual/latest.html#_secondary_storage_backends)_ section in the ccache manual for details on how to configure ccache.

See also [HTTP storage](https://github.com/ccache/ccache/wiki/HTTP-storage).

## Table of contents

[Redis](#redis)\
[Twemproxy](#twemproxy)\
[SSDB](#ssdb)\
[Tendis](#tendis)\
[Ardb](#ardb)\
[Kvrocks](#kvrocks)\
[RocksDB-Server](#rocksdb-server)\
[DynomiteDB](#dynomitedb)

## Redis

[Redis](https://redis.io) is an open source data store server that can be used as an [LRU cache](https://redis.io/topics/lru-cache) for secondary ccache storage.

1. Add something like this to the Redis configuration:

   ```cfg
   # Allow up to 2 GB of cache:
   maxmemory 2G
   # Configure LRU (least recently used) eviction:
   maxmemory-policy allkeys-lru
   ```

2. Add `secondary_storage = redis://YOUR_SERVER` to your ccache configuration (or set `CCACHE_SECONDARY_STORAGE=redis://YOUR_SERVER` if you're using environment variables).

**NOTE**: Since Redis is an in-memory database it may not be a good idea to use a single server for a large caches but instead set up a server cluster. That can be done with the `shards` attribute described in _[Secondary storage backends](https://ccache.dev/manual/latest.html#_secondary_storage_backends)_.

**TODO**: Maybe write some recommendation about [persistence](https://redis.io/topics/persistence)?

## Twemproxy

As an alternative to ccache's own client-side partitioning support via the `shards` attribute, you can use proxy-assisted partitioning with a local proxy like [twemproxy (nutcracker)](https://github.com/twitter/twemproxy). Configuration looks something like this:

```yaml
pool:
  listen: 127.0.0.1:6379
  preconnect: true
  redis: true
  servers:
    - 1.2.3.4:6379:3 server1
    - 5.6.7.8:6379:4 server2
```

With this `nutcracker.yml`, connections to localhost (127.0.0.1) will be forwarded to server1 (1.2.3.4) and server2 (5.6.7.8). The weights (3 and 4 in the example) can be either 1 for all servers (even distribution) or the allocated memory for each in case of different sizes.

## KeyDB

**TODO**: https://keydb.dev

## SSDB

**TODO**: https://ssdb.io

## Tendis

**TODO**: https://github.com/Tencent/Tendis

## Ardb

**TODO**: https://github.com/yinqiwen/ardb

## KvRocks

**TODO**: https://github.com/KvrocksLabs/kvrocks

## RocksDB-Server

**TODO**: https://github.com/tidwall/rocksdb-server

High availability and cross-datacenter replication:

## DynomiteDB

**TODO**: https://github.com/Netflix/dynomite
