# Building

## Linux

### Dependencies

#### Debian/Ubuntu
Tested on Debian 8 "Jessie"

Basics
```apt-get install git cmake build-essential```


Build Dependencies
```
apt-get install libsdl1.2-dev libsdl-ttf2.0-dev libsdl-image1.2-dev libsdl-net1.2-dev libboost-dev libboost-filesystem-dev libalut-dev libglew-dev libopenal-dev libfreetype6-dev libvorbisfile3 libvorbis-dev libxerces-c-dev libcurl4-openssl-dev libogg-dev libpng12-dev
```
Optional Dependencies
```
apt-get install cmake-curses-gui
```
For changing Compile options with out editing CMake files.


Dedicated Server UI dependencies (not required for Client or builds)
```
apt-get install python-qt4
```

#### Fedora 36 - WORK IN PROGRESS

```
dnf install git make cmake gcc gcc-c++ clib curl-devel SDL-static SDL_sound-devel SDL_ttf-devel SDL_gfx-devel SDL_mixer-devel SDL_image-devel SDL_net-devel boost-devel glew-devel freealut-devel freeglut-devel freetype-devel libvorbis-devel libpng12-devel
```

Download Xerces-C 2.8.0 and setup include directory for building
```
wget https://archive.apache.org/dist/xerces/c/2/sources/xerces-c-src_2_8_0.tar.gz
tar -zxvf xerces-c-src_2_8_0.tar.gz
cd xerces-c-src_2_8_0/src/xercesc
./configure --prefix=$(pwd)
make install
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$(pwd)/xerces-c-src_2_8_0/src/xercesc/include/xercesc
```

### Compiling
run `./dobuild`  
This will create the build directory, compile coldest and create a tarball with source and binaries.

---

## Xerces-C 2.8

Currently CAZ requires an older version of Xerces-C. Here is how to build it on Linux if it is not in your distro's package manager. Tested on Fedora 36.

```
cd coldestgame
export CAZROOT=$(pwd)
wget https://archive.apache.org/dist/xerces/c/2/sources/xerces-c-src_2_8_0.tar.gz
tar -zxvf xerces-c-src_2_8_0.tar.gz
export XERCESCROOT=$(pwd)/xerces-c-src_2_8_0
cd $XERCESCROOT/src/xercesc
autoconf
./runConfigure -plinux -cgcc -xg++ -minmem -nsocket -tnative -rpthread
make

if [ ! -e $CAZROOT/build ]; then mkdir $CAZROOT/build; fi
cd $CAZROOT/build
cmake -DCMAKE_BUILD_TYPE=Release -DXercesC_INCLUDE_DIRS=$XERCESCROOT/src -DXercesC_LIBRARIES=$XERCESCROOT/lib/libxerces-c.so ..
make -j2 && cp coldestaz caz* .. || echo "BUILD ERROR"
```