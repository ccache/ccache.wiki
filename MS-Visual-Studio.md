ccache supports caching compilation output of MSVC since version 4.6.

## Tips

* Install ccache from https://ccache.dev/download.html or perhaps https://community.chocolatey.org/packages/ccache
* Do not use `/Zi` debugging (`/Z7` is okay)
  - If you use a project file, do not use `DebugInformationFormat=ProgramDatabase` (`OldStyle` is okay)
* Do not use /Yc to write pre-compiled headers (PCH)
* Do not have any force included headers (/FI)
* Compile a single file at a time, by using `msbuild /p:UseMultiToolTask=true`
  - If you use a project file, include `%(Filename)` within `<ObjectFileName>`

## Usage

### Impersonate cl.exe for MSBuild
* Download or install `ccache`.
* Make a copy of or link to `ccache.exe` called `cl.exe` in a directory that is not in %PATH%.
  * Eg. `cp c:\ProgramData\chocolatey\lib\ccache\tools\ccache-4.6.1-windows-x86_64\ccache.exe \ProgramData\chocolatey\bin\cl.exe`
* Make `MSBuild` use this copy of `ccache.exe` as the compiler. Assuming the path is `c:\ProgramData\chocolatey\bin`, either:
  1) `msbuild /p:CLToolPath=c:\ProgramData\chocolatey\bin ...`, or:
  2) Create a file called `Directory.Build.props` adjacent to or above your project file with the following contents:
```
<Project>
  <PropertyGroup>
    <CLToolPath>C:\ProgramData\chocolatey\bin\</CLToolPath>
  </PropertyGroup>

  <!-- The following will set the needed properties described in Tips above -->
  <!-- Creation of a precompiled header will have to be disabled separately -->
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

### Prefix method
* For `MSBuild`, instead of copying `ccache.exe` to `cl.exe`, addition to the above setup, you can set `CLToolExe` property to `ccache.exe`, but you must also set `CCACHE_PREFIX` to `cl.exe`.
  * The other necessary properties will still need to be configured.
* For other build systems, configure your build tool to use `CC=ccache.exe cl.exe` or however else is needed to prefix the compilation command.


## References

* https://github.com/mbitsnbites/buildcache/blob/master/doc/usage.md
* https://devblogs.microsoft.com/cppblog/improved-parallelism-in-msbuild/
* https://docs.microsoft.com/en-us/cpp/build/reference/mp-build-with-multiple-processes?view=msvc-170&viewFallbackFrom=vs-2019
* https://docs.microsoft.com/en-us/cpp/build/reference/compiler-options-listed-by-category?view=msvc-170
* https://docs.microsoft.com/en-us/visualstudio/msbuild/msbuild-command-line-reference?view=vs-2022
