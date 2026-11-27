# YGOPro macOS Compilation Guide

> Note: macOS compilation support is still experimental, contributions to improve it are welcome.

## 1. Preparation

### 1.1 Required Software

* **YGOPro distribution**
  - Used to obtain card database and card images, the database is essential
  - You can also build a card database by yourself according to the [Card Database](https://github.com/Fluorohydride/ygopro/wiki/Card-Database) description

* **Git**

* **Homebrew**

* **Command Line Tools for Xcode**
  - Usually installed automatically when installing Homebrew or Xcode
  - The project does not use the Xcode IDE

* **[Premake](https://github.com/premake/premake-core/releases)**
  - The project currently only supports the Premake build system, CMake is unusable due to lack of maintenance

### 1.2 Dependencies

Install the following dependencies via Homebrew:

```bash
brew install premake freetype libevent libx11 sqlite opus opusfile libvorbis libjpeg-turbo libpng zlib xz
```

Dependencies that need to be manually downloaded (source code) and statically compiled:

* **[Irrlicht](https://github.com/mercury233/irrlicht)**
  - This is a modified version of Irrlicht with added Chinese support and other features
  - If using the original Irrlicht, version 1.8 is not supported, you need to use the unreleased 1.9 version (trunk), and input methods and clipboard will not work

* **[Lua](https://www.lua.org/download.html)**
  - Only versions 5.3.x and 5.4.x are supported
  - Needs to be compiled with C++ instead of the default C compiler, so static compilation is required

* **[miniaudio](https://github.com/mackron/miniaudio)**
  - Due to project specifics, it cannot be installed through Homebrew or other package managers, static compilation is required
  - Only version 0.11.26 is supported, and you need to use the `miniaudio_split` version from it

## 2. Getting the Source Code

### 2.1 Clone the Repository

Use Git to clone the repository, making sure to include all submodules:

```bash
# Complete clone of code and submodules (recommended)
git clone --recursive https://github.com/Fluorohydride/ygopro.git
cd ygopro

# Or step by step
git clone https://github.com/Fluorohydride/ygopro.git
cd ygopro
git submodule update --init

# Switch submodules to the correct branch
cd ocgcore
git checkout master 
cd ..
cd script
git checkout master 
cd ..
```

### 2.2 Install Dependencies

* Extract the downloaded Irrlicht to the project root directory and rename it to `irrlicht`
* Extract the downloaded Lua to the project root directory and rename it to `lua`
* Download miniaudio, and copy the c and h files from `miniaudio/extras/miniaudio_split` to the `miniaudio` folder in the project root directory (please create this folder manually)
* Also copy `extras/decoders` from the miniaudio sources to `miniaudio/extras/decoders` in the project for Opus/Vorbis support.

### 2.3 Copy Description Files

Copy all subfolders in the premake folder to the project root directory. These folders contain the premake description files needed to compile each dependency library.

```bash
cp -pr premake/* .
cp -pr resource/* .
```

## 3. Generate Project and Compile

### 3.1 Generate Project Files

Use Premake to generate the Makefile. Explicitly specify the Homebrew sqlite and zlib paths to avoid selecting the system versions; use the following command on both Intel and Apple Silicon:

```bash
DYLD_LIBRARY_PATH=$(brew --prefix)/lib premake5 gmake \
  --sqlite-include-dir=$(brew --prefix sqlite)/include \
  --sqlite-lib-dir=$(brew --prefix sqlite)/lib \
  --zlib-include-dir=$(brew --prefix zlib)/include \
  --zlib-lib-dir=$(brew --prefix zlib)/lib
```

### 3.2 Directory Structure

After successful configuration, the project directory structure should look like this (some files omitted):

```
├── build
├── gframe
├── irrlicht
│   ├── include
│   └── source
│       └── Irrlicht
├── lua
│   └── src
├── miniaudio
├── ocgcore
├── script
├── sound
└── textures
```

### 3.3 Compile the Project

Go to the build directory and execute the make command:

```bash
cd build
make config=release # or make config=debug
```

After compilation, the generated executable will be located in the `bin/release` or `bin/debug` directory.

## 4. Running and Debugging

### 4.1 Basic Running

1. Copy the following files from the YGOPro distribution to the project root directory:
   - `cards.cdb`
   - `pics` folder
   - `deck` folder

2. Create a symbolic link for easier execution:
    ```bash
    ln -s bin/release/YGOPro ./ygopro
    # or ln -s bin/debug/YGOPro ./ygopro
    ```

3. Run `./ygopro`

### 4.2 Using App Bundle

1. Generate the App bundle

    ```bash
    mkdir -p ygopro.app/Contents/MacOS
    cp ./bin/release/YGOPro ./ygopro.app/Contents/MacOS/ygopro
    ```

2. Run the program

    ```bash
    ./ygopro.app/Contents/MacOS/ygopro
    ```

    Or double-click `ygopro.app` from Finder to run it.

    The program will automatically determine its location and choose the correct working directory.

    Since the App bundle is unsigned, the first time you run it, you may get a warning saying "Cannot be opened because it is from an unidentified developer." You need to allow it in System Settings.

> TODO: Currently, the program does not work like other macOS applications. Database, card images, and other resource files should be placed in the `Contents/Resources` directory, and configuration and deck files should be placed in the user's directory.

## 5. Common Issues

See [FAQ for Building](https://github.com/Fluorohydride/ygopro/wiki/%E7%BC%96%E8%AF%91%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98)