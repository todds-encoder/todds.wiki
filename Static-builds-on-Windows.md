Install Visual Studio 2022 Community Edition: https://visualstudio.microsoft.com/es/vs/community/

Install Intel ISPC and ensure that C:\Program Files\ISPC\ispc-v1.18.0-windows\bin is in your path: https://github.com/ispc/ispc

Install CMake: https://cmake.org/download/

Install ninja and ensure that it is in your PATH: https://github.com/ninja-build/ninja/releases

Install git: https://git-scm.com/

To setup the todds repository, launch the x64 Native Tools Command Prompt for VS 2022 and run:

```
git clone https://github.com/joseasoler/todds.git
cd todds
git submodule update --init --recursive
cd vcpkg
.\bootstrap-vcpkg.bat

```

To compile, just run:

```
cmake --preset config-windows-release
cmake --build --target install --preset build-windows-release
```
