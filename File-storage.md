Ccache 4.4+ has support for using network filesystems to communicate with a server for the purpose of sharing cache results with others. This page contains hints on how to set up such a server for use with ccache.

See the [secondary storage backends](https://ccache.dev/manual/latest.html#_secondary_storage_backends) section in the ccache manual for details on how to configure ccache.

See also [HTTP storage](https://github.com/ccache/ccache/wiki/HTTP-storage) and [Redis storage](https://github.com/ccache/ccache/wiki/Redis-storage).

## NFS

See [Linux NFS-HOWTO](http://nfs.sourceforge.net/nfs-howto/) for tips on how to set up a new server.

1. Make sure that the NFS server is mounted on all the NFS clients:

   ```cfg
   mount YOUR_SERVER:/cache /mnt/cache
   ```

2. Add `secondary_storage = file:///mnt/cache` to your ccache configuration (or set `CCACHE_SECONDARY_STORAGE=file:///mnt/cache` if you're using environment variables).

A downside with this setup is that it has no automatic cleanup of obsolete cache entries. You can however set up periodic cleanup yourself by running ccache with the [`--trim-dir` option](https://ccache.dev/manual/latest.html#_options_for_secondary_storage), e.g. via [cron](https://en.wikipedia.org/wiki/Cron).
