ccache supports caching compilation output of MSVC since version 4.6.

## Tips

* Install ccache from https://ccache.dev/download.html or perhaps https://community.chocolatey.org/packages/ccache
* Do not use `/Zi` debugging (`/Z7` is okay)
  - If you use a project file, do not use `DebugInformationFormat=ProgramDatabase` (`OldStyle` is okay)
* Do not use `/Yc` to write pre-compiled headers (PCH)
* Do not use any forced included files (`/FI`)
* Compile a single file at a time, by using `msbuild /p:UseMultiToolTask=true`
  - If you use a project file, include `%(Filename)` within `<ObjectFileName>`
* If using Visual Studio with incremental builds, ensure the cache is located within `%APPDATA` or `%TEMP%`. Visual Studio tracks compilation inputs and outputs via syscall hooks and will treat ccache's auxiliary outputs, such as statistics and temporary output files, as relevant to the build. When these files are updated or removed, Visual Studio will consider the project inputs dirty and trigger unnecessary rebuilds.

## Usage

When using CMake, you can add the following CMake code to enable `ccache` usage:

```cmake
find_program(ccache_exe ccache)
if (ccache_exe)
  file(COPY_FILE
    ${ccache_exe} ${CMAKE_BINARY_DIR}/cl.exe
    ONLY_IF_DIFFERENT)

  set(CMAKE_VS_GLOBALS
    "CLToolExe=cl.exe"
    "CLToolPath=${CMAKE_BINARY_DIR}"
    "TrackFileAccess=false"
    "UseMultiToolTask=true"
    "DebugInformationFormat=OldStyle"
  )
endif()
```

### Alternative 1: Masquerade as the compiler

* Make a copy of (or link to) `ccache.exe` called `cl.exe` in a directory that is not in `%PATH%`.
  * Example: `cp c:\ProgramData\chocolatey\lib\ccache\tools\ccache-4.6.1-windows-x86_64\ccache.exe \ProgramData\chocolatey\bin\cl.exe`
* Make MSBuild use this copy of `ccache.exe` as the compiler. Assuming the path is `c:\ProgramData\chocolatey\bin`, either:
  1) `msbuild /p:CLToolPath=c:\ProgramData\chocolatey\bin ...`, or
  2) Create a file called `Directory.Build.props` adjacent to or above your project file with the following contents:
        ```xml
        <Project>
          <PropertyGroup>
            <CLToolPath>C:\ProgramData\chocolatey\bin\</CLToolPath>
          </PropertyGroup>

          <!-- The following will set the needed properties described in Tips above. -->
          <!-- Creation of a precompiled header will have to be disabled separately. -->
          <PropertyGroup>
            <UseMultiToolTask>true</UseMultiToolTask>
          </PropertyGroup>
          <ItemDefinitionGroup>
            <ClCompile>
              <DebugInformationFormat>OldStyle</DebugInformationFormat>
              <ForcedIncludeFiles />
              <ObjectFileName>$(IntDir)%(FileName).obj</ObjectFileName>
              <PrecompiledHeader>NotUsing</PrecompiledHeader>
            </ClCompile>
          </ItemDefinitionGroup>
        </Project>
        ```

### Important

* Versions prior to v4.7 require masquerading ccache executable (renamed to `cl.exe`) to be outside of system PATH. Note that Chocolatey provides an option to insert `c:\ProgramData\chocolatey\bin` (path used in examples) into system PATH during installation. In such case you may use a direct ccache path, for example `C:\ProgramData\chocolatey\lib\ccache\tools\ccache-4.6.3-windows-x86_64` or upgrade to v4.7 or later.
* `/p:CLToolExe` can not be used. Always use `/p:CLToolPath` alone when invoking msbuild.

### Alternative 2: Add ccache.exe as a prefix

Configure your build tool to use `CC="ccache.exe cl.exe"` or whatever else is needed to prefix the compilation command with `ccache.exe`.

## References

* https://github.com/mbitsnbites/buildcache/blob/master/doc/usage.md
* https://devblogs.microsoft.com/cppblog/improved-parallelism-in-msbuild/
* https://docs.microsoft.com/en-us/cpp/build/reference/mp-build-with-multiple-processes?view=msvc-170&viewFallbackFrom=vs-2019
* https://docs.microsoft.com/en-us/cpp/build/reference/compiler-options-listed-by-category?view=msvc-170
* https://docs.microsoft.com/en-us/visualstudio/msbuild/msbuild-command-line-reference?view=vs-2022
