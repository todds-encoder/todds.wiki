```sudo apt update && sudo apt upgrade
sudo apt install software-properties-common
sudo add-apt-repository ppa:ubuntu-toolchain-r/test
sudo apt install build-essential pkg-config autoconf autoconf-archive libdbus-1-dev libxi-dev libxtst-dev curl zip unzip tar bison libxrender-dev libxrandr-dev ninja-build g++-13
sudo snap install cmake --classic
cd ..
git clone https://github.com/joseasoler/todds.git
cd todds
python3 ./tools/get_ispc.py
PATH=$PATH:[PATH TO TODDS]/ispc/bin

git submodule update --init --recursive
cmake --preset cfg-linux-rel-gcc
cmake --build --target install --preset linux-rel-gcc
```