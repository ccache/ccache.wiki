Ccache 4.4+ has support for using HTTP to communicate with a server for the purpose of sharing cache results with others. This page contains hints on how to set up such a server for use with ccache.

See the [secondary storage backends](https://ccache.dev/manual/latest.html#_secondary_storage_backends) section in the ccache manual for details on how to configure ccache.

See also [Redis storage](https://github.com/ccache/ccache/wiki/Redis-storage).

## NGINX

[NGINX](https://www.nginx.com) is an open source web server that can be used as a simple secondary ccache storage:

1. Add something similar to this to the `server` part of the configuration:

   ```cfg
   location /cache/ {
     # Where to store cache files (must exist with proper file permissions already):
     root /path/to/cache/directory;
     # Enable needed HTTP methods:
     dav_methods PUT DELETE;
     # Allow creating subdirectories:
     create_full_put_path on;
     # Allow up to 100 MiB of cache:
     client_max_body_size 100M;
   }
   ```

2. Add `secondary_storage = http://YOUR_SERVER/cache/` to your ccache configuration (or set `CCACHE_SECONDARY_STORAGE=http://YOUR_SERVER/cache/` if you're using environment variables).

**NOTE**: Depending on how NGINX is built on your system, you may need to install the [ngx_http_dav_module](http://nginx.org/en/docs/http/ngx_http_dav_module.html) module as well.

A downside with this setup is that it has no automatic cleanup of obsolete cache entries. You can however set up periodic cleanup yourself by running ccache with the [`--trim-dir` option](https://ccache.dev/manual/latest.html#_options_for_secondary_storage), e.g. via [cron](https://en.wikipedia.org/wiki/Cron).

## bazel-remote

[bazel-remote](https://github.com/buchgr/bazel-remote/) is an open source server that is intended to be used as a remote build cache for Bazel, but it can be configured to work as a secondary ccache storage as well:

1. Start `bazel-remote` with something like `--dir /path/to/cache/directory --max_size 10 --disable_http_ac_validation`. `--disable_http_ac_validation` is important since that tells bazel-remote to accept any entry values in the `/ac/` (action cache) part.
2. Add `secondary_storage = http://YOUR_SERVER:8080|layout=bazel` to your ccache configuration (or set `CCACHE_SECONDARY_STORAGE='http://YOUR_SERVER:8080|layout=bazel'` if you're using environment variables).

This setup gives you automatic LRU cleanup of entries.

**NOTE**: Using `--disable_http_ac_validation` for storing arbitrary data in the Bazel cache is a bit of a hack. Make sure that the server administrator thinks that it is OK to sneak ccache entries into the Bazel cache that way. There is no risk of collision, though, since ccache entries will never have the same key as action cache entries.

## Apache

**TODO**: https://httpd.apache.org

**NOTE**: Need mod_dav

## lighttpd

**TODO**: https://www.lighttpd.net

**NOTE**: Need lighttpd-mod-webdav

## OpenLiteSpeed

**TODO**: https://openlitespeed.org

**NOTE**: No native WebDav module?

## Google Cloud Storage (GCS)

To use [Google Cloud Storage](https://cloud.google.com/storage), set the `bearer-token` attribute for the backend.

TODO: Add example.