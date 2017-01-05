# Building

## Linux

### Dependencies

#### Debian/Ubuntu
Tested on Debian 8 "Jessie"

Basics
```apt-get install git cmake build-essential```


Build Dependencies
```
apt-get install libsdl1.2-dev llibsdl-ttf2.0-dev libsdl-image1.2-dev libsdl-net1.2-dev libboost-dev libboost-filesystem-dev libalut-dev libglew-dev libopenal-dev libfreetype6-dev libvorbisfile3 libvorbis-dev libxerces-c-dev libcurl4-openssl-dev libogg-dev libpng12-dev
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

### Compiling
run `./dobuild`  
This will create the build directory, compile coldest and create a tarball with source and binaries.