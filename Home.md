## ygopro
A script engine for "yu-gi-oh!" and sample gui

### User Manual
see [wiki page](https://github.com/Fluorohydride/ygopro/wiki/User-Manual).
### Build (CMake)
First get dependences, for details, see wiki (to be added).   
Then generate project files to build:  
```
# get source code
git clone https://github.com/Fluorohydride/ygopro.git
cd ygopro
git submodule update --init --recursive

# out-of-source build
mkdir build && cd build  

# Linux
# generate make file
cmake -DCMAKE_BUILD_TYPE=Release -G "Unix Makefiles" ..  
# build
make

# Windows
# generate visual studio project
cmake -G "Visual Studio 15 2017" ..
# open \build\ygopro.sln and build

# or use cmake GUI to config and generate project files
```
### Card Scripting
to be added
### Contribution Guidelines
to be added