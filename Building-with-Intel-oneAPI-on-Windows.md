Download Intel® oneAPI Base Toolkit: https://www.intel.com/content/www/us/en/developer/tools/oneapi/base-toolkit-download.html

Download Boost

Edit project-config.jam and add:

`using clang-win : 2023.0.0.20221201 : "C:/Program Files (x86)/Intel/oneAPI/compiler/latest/windows/bin-llvm/clang-cl.exe" ;`

but modify the version and path accordingly.

Launch intel oneAPI command prompt 64 and execute this command:

b2 install -prefix=..\lib\boost --without-python --without-graph_parallel --without-mpi toolset=clang-win link=static address-model=64 architecture=x86 runtime-link=static