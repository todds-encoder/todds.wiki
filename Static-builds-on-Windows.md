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
mkdir build
cd build
cmake -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=[path in which todds will be placed] -DCMAKE_TOOLCHAIN_FILE=[path to vcpkg]/scripts/buildsystems/vcpkg.cmake -DVCPKG_TARGET_TRIPLET=x64-windows-static -DCMAKE_MSVC_RUNTIME_LIBRARY=MultiThreaded ..
cmake --build . --target install
```

Linux equivalent:

Ubuntu deps for the wiki (not needed for static): `sudo apt install libboost-all-dev libfmt-dev libhwloc-dev libhyperscan-dev libopencv-dev libtbb-dev ninja-build`

Needed for static build: `sudo apt install autoconf bison libtool libdbus-1-dev libxrandr-dev libxtst-dev ninja-build`

`mkdir build && cd build && rm -rf * && cmake -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=./ -DCMAKE_TOOLCHAIN_FILE=../vcpkg/scripts/buildsystems/vcpkg.cmake -DVCPKG_TARGET_TRIPLET=x64-linux .. && cmake --build . --target install`

MacOS prerequisites: 
`xcode-select --install`

Get build dependencies:
* `brew install cmake ninja autoconf automake libtool pkg-config`

Apple Silicon:

`cmake -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=./ -DCMAKE_TOOLCHAIN_FILE=../vcpkg/scripts/buildsystems/vcpkg.cmake -DTODDS_NEON_SIMD=on -DTODDS_REGULAR_EXPRESSIONS=off -DVCPKG_TARGET_TRIPLET=arm64-osx .. && cmake --build . --target install`
