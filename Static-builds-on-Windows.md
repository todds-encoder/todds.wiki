Install Visual Studio 2022 Community Edition: https://visualstudio.microsoft.com/es/vs/community/

Install Intel ISPC and ensure that C:\Program Files\ISPC\ispc-v1.18.0-windows\bin is in your path: https://github.com/ispc/ispc

Install CMake: https://cmake.org/download/

Install ninja and ensure that it is in your PATH: https://github.com/ninja-build/ninja/releases

Install git: https://git-scm.com/

Install vcpkg: https://vcpkg.io/en/getting-started.html

Install dependencies with vcpkg:

```
.\vcpkg.exe install boost:x64-windows-static
.\vcpkg.exe install fmt:x64-windows-static
.\vcpkg.exe install hyperscan:x64-windows-static
.\vcpkg.exe install hwloc:x64-windows-static
```

Unfortunately the version of tbb currently included in vcpkg seems to be lacking some required features so it must be compiled from source.

Launch the x64 Native Tools Command Prompt for VS 2022 and run:

```
git clone https://github.com/oneapi-src/oneTBB.git
cd oneTBB
git checkout v2021.6.0
mkdir build
cd build
cmake -G Ninja -DCMAKE_INSTALL_PREFIX=[path for onetbb] -DCMAKE_BUILD_TYPE=Release -DBUILD_SHARED_LIBS=OFF -DCMAKE_TOOLCHAIN_FILE=[path to vcpkg]/scripts/buildsystems/vcpkg.cmake -DVCPKG_TARGET_TRIPLET=x64-windows-static -DCMAKE_MSVC_RUNTIME_LIBRARY=MultiThreaded -DTBB_TEST=OFF ..
cmake --build .
cmake --install .
```

To compile png2dds, launch the x64 Native Tools Command Prompt for VS 2022 and run:


```
git clone https://github.com/joseasoler/png2dds.git
cd png2dds
mkdir build
cd build
cmake -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_TOOLCHAIN_FILE=[path to vcpkg]/scripts/buildsystems/vcpkg.cmake -DVCPKG_TARGET_TRIPLET=x64-windows-static -DTBB_DIR=[path for onetbb] -DCMAKE_MSVC_RUNTIME_LIBRARY=MultiThreaded ..
```

