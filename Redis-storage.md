Ccache 4.4+ has support for using the Redis protocol to communicate with a server for the purpose of sharing cache results with others. This page contains hints on how to set up such a server for use with ccache.

With ccache 4.13+, you can use a Redis storage helper (both for plain Redis and Redis over TLS/SSL or local unix socket); see [Storage helpers](https://ccache.dev/storage-helpers.html) for details.

See the _[Remote storage backends](https://ccache.dev/manual/latest.html#_remote_storage_backends)_ section in the ccache manual for details on how to configure ccache.

In general, ccache will use the EXISTS and GET commands to read from the cache server. To optionally also update cache entries, ccache will use the SET command, and furthermore, ccache may use the DEL command. 

See also [HTTP storage](https://github.com/ccache/ccache/wiki/HTTP-storage).

## Redis

### Redis CE

[Redis](https://redis.io) is an open source data store server that can be used as an [LRU cache](https://redis.io/docs/latest/develop/reference/eviction/) for remote ccache storage.

1. Add something like this to the Redis configuration:

   ```cfg
   # Allow up to 2 GB of cache:
   maxmemory 2G
   # Configure LRU (least recently used) eviction:
   maxmemory-policy allkeys-lru
   ```

2. Add `remote_storage = redis://YOUR_SERVER` to your ccache configuration (or set `CCACHE_REMOTE_STORAGE=redis://YOUR_SERVER` if you're using environment variables).

**NOTE**: Since Redis is an in-memory database it may not be a good idea to use a single server for a large caches but instead set up a server cluster. That can be done with the `shards` attribute described in _[Remote storage backends](https://ccache.dev/manual/latest.html#_remote_storage_backends)_.

**NOTE**: Since Redis is single-threaded, you might need to run more than one instance per server.
See for instance _[13 Years Later – Does Redis Need a New Architecture?](https://redis.com/blog/redis-architecture-13-years-later/)_ which recommends not having more than 25 GB per Redis process.

**TODO**: Maybe write some recommendation about [persistence](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/)?

Options:

* RDB (Redis Database): The RDB persistence performs point-in-time snapshots of your dataset at specified intervals.

* AOF (Append Only File): The AOF persistence logs every write operation received by the server, that will be played again at server startup, reconstructing the original dataset. 

* None (No Persistence): The database is kept in-memory only, and deleted when the server is restarted for any reason.

* NDS (Naive Disk Store): The NDS persistence is implemented by persisting every change to a key to an on-disk
database, through a periodic "flush" of all keys that have changed (controlled by the same logic as RDB dumps).

Note:

The NDS is based on a _patched_ version of Redis. There are also other alternative Redis-compatible disk-based databases.

### Valkey

[Valkey](https://valkey.io/) is a fork from the open source Redis project right before the transition to their new source available licenses.

* <https://github.com/valkey-io/valkey>

Note:

Redis version 7 initially used a BSD license. Redis version 8 changed licenses again (see [blog](https://redis.io/blog/agplv3/)), from SSPL to AGPLv3.

### Redis Enterprise

Commercial Redis (not Open Source) had something called ["Redis on Flash"](https://web.archive.org/web/20220925144656/https://docs.redis.com/latest/rs/databases/redis-on-flash/).

The feature is now called ["Redis Flex"](https://redis.io/docs/latest/operate/rs/databases/flash/), and changed from RocksDB to Speedb.

References:

* https://redis.io/blog/introducing-auto-tiering/

* https://redis.io/blog/redis-on-flash-now-3-7x-faster/

### Redis with NDS

See [REDIS-NDS](https://github.com/mpalmer/redis/tree/nds-2.6) and [LMDB](https://github.com/LMDB/lmdb) (liblmdb).

Updated version [REDIS-NDS](https://github.com/afbjorklund/redis/tree/nds-7.0) (2.6->7.0)

References:

* _[Redis Rethought: Exciting Extremes with Larger-Than-Memory Datasets](https://web.archive.org/web/20230327023434/https://www.anchor.com.au/blog/2013/04/redis-rethought-exciting-extremes-with-larger-than-memory-datasets/)_
* _[Second strike with Lightning!](https://web.archive.org/web/20230327022727/https://www.anchor.com.au/blog/2013/05/second-strike-with-lightning/)_ (replacing Kyoto Cabinet with LMDB)

* _[In-Memory Microbenchmark](http://www.lmdb.tech/bench/inmem/)_
* _[On-Disk Microbenchmark](http://www.lmdb.tech/bench/ondisk/)_

## Alternative servers

Most alternative servers use [LevelDB](https://github.com/google/leveldb) or [RocksDB](https://github.com/facebook/rocksdb) for the disk storage. Some also offer [memory-mapped](https://en.wikipedia.org/wiki/Memory-mapped_file) databases.

### Kvrocks

[Apache Kvrocks](https://kvrocks.apache.org/) is a distributed key value NoSQL database that uses RocksDB as storage engine and is compatible with Redis protocol.

* <https://github.com/apache/kvrocks>

1. Docker
```
docker run -d -p 6666:6666 apache/kvrocks --bind 0.0.0.0
redis-cli -p 6666
```

See https://kvrocks.apache.org/docs/getting-started

### Redka

[Redka](https://antonz.org/redka/) is Redis re-implemented with SQL, either SQLite (in-memory or disk-based) or PostgreSQL. It is not as fast, but simple to maintain.

* <https://github.com/nalgeon/redka>

1. In-memory
```
docker run --rm -p 6379:6379 nalgeon/redka
```

2. Disk-based
```
docker run -d -p 7379:6379 -v /data nalgeon/redka redka.db
redis-cli -p 7379
```

See https://github.com/nalgeon/redka/blob/main/docs/usage-standalone.md

### SableDB

[SableDB](https://sabledb-io.github.io/sabledb/) is a key-value NoSQL database that utilizes RocksDB as its storage engine and is compatible with the Valkey protocol.

* https://github.com/sabledb-io/sabledb

### KeyDB

[KeyDB](https://keydb.dev/) is a fork of Redis from 2021, with a focus on multithreading, memory efficiency, and high throughput.

* <https://github.com/Snapchat/KeyDB>

KeyDB FLASH (currently a Beta feature) is built on RocksDB and is persistent to the storage medium (normally SSD).

* <https://docs.keydb.dev/docs/flash/>

### Aerospike

[Aerospike](https://aerospike.com/) is an open source database that can be used for remote ccache storage, both memory and disk based.

* <https://github.com/aerospike/aerospike-server>

One can use the Redis backend with the "skyhook" proxy, or a custom ccache Aerospike backend using [libaerospike](https://github.com/aerospike/aerospike-client-c).

* <https://github.com/aerospike-community/skyhook>

### Tendis

[Tendis](http://tendis.cn/) is a high-performance distributed storage system which is fully compatible with the Redis protocol.

* <https://github.com/Tencent/Tendis>

## High Availability

High availability and cross-datacenter replication:

### Redis Cluster

**TODO**: https://redis.io/docs/latest/operate/oss_and_stack/management/scaling/

### Redis Sentinel

**TODO**: https://redis.io/docs/latest/operate/oss_and_stack/management/sentinel/

### DynomiteDB

**TODO**: https://github.com/Netflix/dynomite

## Proxy

### Twemproxy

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

### Redis Cluster Proxy

[Redis Cluster](https://redis.io/docs/manual/scaling/) is a deployment topology that needs client support. It has both master nodes and replica nodes in the cluster, always communicating with each other.

This client support is **not** available in ccache directly. However, you can use [redis-cluster-proxy](https://github.com/RedisLabs/redis-cluster-proxy) to communicate with such a cluster. It will handle the connection to the cluster and provides a regular address such as `127.0.0.1:7777`.

Example:

```
redis-cluster-proxy --bind 127.0.0.1 --port 7777 127.0.0.1:7000
```
