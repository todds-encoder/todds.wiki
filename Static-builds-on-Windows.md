Install Visual Studio 2022 Community Edition: https://visualstudio.microsoft.com/es/vs/community/

Install Intel ISPC and ensure that C:\Program Files\ISPC\ispc-v1.18.0-windows\bin is in your path: https://github.com/ispc/ispc

Install CMake: https://cmake.org/download/

Install ninja and ensure that it is in your PATH: https://github.com/ninja-build/ninja/releases

Install git: https://git-scm.com/

Install vcpkg: https://vcpkg.io/en/getting-started.html

Install dependencies with vcpkg:

```
.\vcpkg.exe install boost-filesystem:x64-windows-static
.\vcpkg.exe install boost-nowide:x64-windows-static
.\vcpkg.exe install fmt:x64-windows-static
.\vcpkg.exe install hyperscan:x64-windows-static
.\vcpkg.exe install hwloc:x64-windows-static
.\vcpkg.exe install opencv:x64-windows-static
.\vcpkg.exe install tbb:x64-windows-static
```

To compile todds, launch the x64 Native Tools Command Prompt for VS 2022 and run:

```
git clone https://github.com/joseasoler/todds.git
cd todds
git submodule update --init --recursive
cd vcpkg
.\bootstrap-vcpkg.bat
cd ..
mkdir build
cd build
cmake --preset config-windows-release
cmake --build . --target install
```
