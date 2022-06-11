Since v4.6, ccache supports caching compilation output of MSVC.

* Install ccache (https://community.chocolatey.org/packages/ccache is one way)
* Do not use /Zi debugging (/Z7 is okay).
  - If you use a project file, do not use <DebugInformationFormat>ProgramDatabase (OldStyle is okay);
* Do not use /Yc to write pre-compiled headers (PCH);
* Compile a single file at a time, by using msbuild /p:UseMultiToolTask=true;
  - If you use a project file, include %(Filename) within `<ObjectFileName>`

Either make a copy of or link to "ccache.exe" called "cl.exe" and then tell msbuild to call cl.exe in that directory:
* cp c:\ProgramData\chocolatey\lib\ccache\tools\ccache-4.6.1-windows-x86_64\ccache.exe \ProgramData\chocolatey\bin\cl.exe
* msbuild /p:CLToolPath=c:\ProgramData\chocolatey\bin ...

Or, configure your build tool to use `CC=ccache.exe cl.exe`

### References
* https://github.com/mbitsnbites/buildcache/blob/master/doc/usage.md
* https://devblogs.microsoft.com/cppblog/improved-parallelism-in-msbuild/
* https://docs.microsoft.com/en-us/cpp/build/reference/mp-build-with-multiple-processes?view=msvc-170&viewFallbackFrom=vs-2019
* https://docs.microsoft.com/en-us/cpp/build/reference/compiler-options-listed-by-category?view=msvc-170
* https://docs.microsoft.com/en-us/visualstudio/msbuild/msbuild-command-line-reference?view=vs-2022