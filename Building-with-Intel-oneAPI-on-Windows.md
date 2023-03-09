Download Intel® oneAPI Base Toolkit: https://www.intel.com/content/www/us/en/developer/tools/oneapi/base-toolkit-download.html

Download Boost

Launch intel oneAPI command prompt 64

b2 install –prefix=<install_dir> --without-python --without-graph_parallel --without-mpi toolset=clang-win link=shared address-model=64 architecture=x86 runtime-link=shared

Edit project-config.jam and add:

`using clang-win : 2023.0.0.20221201 : "C:/Program Files (x86)/Intel/oneAPI/compiler/latest/windows/bin-llvm/clang-cl.exe" ;`

but modify the version and path accordingly.

f