## Telling CMake how to use ccache

There are two ways to use [ccache](https://ccache.dev) with [CMake](https://cmake.org), both described in [_Run modes_ in the ccache documentation](https://ccache.dev/manual/4.9.html#_run_modes): you can enable ccache for all compilations by letting ccache masquerade as the compiler, or you can prefix your compilation command with `ccache`. The latter can be done by setting [`CMAKE_<LANG>_COMPILER_LAUNCHER`](https://cmake.org/cmake/help/latest/envvar/CMAKE_LANG_COMPILER_LAUNCHER.html) when running the CMake configuration step.

Example:

```console
$ cmake -D CMAKE_C_COMPILER_LAUNCHER=ccache -D CMAKE_CXX_COMPILER_LAUNCHER=ccache ...
```

## Project-specific ccache configuration

In ccache 4.8 and newer, it is possible to pass project-specific configuration options on the command line like this:

```console
$ ccache [KEY=VALUE …​] compiler [compiler options]
```

For instance, to set [`namespace = myproject`](https://ccache.dev/manual/4.9.html#config_namespace) and [`sloppiness = time_macros`](https://ccache.dev/manual/4.9.html#config_sloppiness), ccache can be invoked like this:

```console
$ ccache namespace=myproject sloppiness=time_macros gcc ...
```

With CMake this can be accomplished by adding the configuration options separated by semicolons.

Example:

```console
$ cmake -D CMAKE_CXX_COMPILER_LAUNCHER='ccache;namespace=myproject;sloppiness=time_macros' ...
```

[`CMAKE_<LANG>_COMPILER_LAUNCHER`](https://cmake.org/cmake/help/latest/variable/CMAKE_LANG_COMPILER_LAUNCHER.html#variable:CMAKE_%3CLANG%3E_COMPILER_LAUNCHER) can also be set as a variable inside a CMake script if you want to keep project-specific ccache settings there.

Note that ccache settings that are not specific to the project but to your personal preferences or the system are better specified in ccache's own [configuration file](https://ccache.dev/manual/4.9.html#_configuration) or by `CCACHE_*` environment variables.
