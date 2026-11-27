# YGOPro Windows Compilation Guide

## 1. Preparation

### 1.1 Required Software

* **YGOPro distribution**
  - Used to obtain card database and card images, the database is essential
  - You can also build a card database by yourself according to the [Card Database](https://github.com/Fluorohydride/ygopro/wiki/Card-Database) description

* **[Visual Studio](https://visualstudio.microsoft.com/vs/community/)**
  - Supports Visual Studio 2015 and higher versions
  - When installing, please check the **Desktop development with C++** component

* **[DirectX SDK](https://www.microsoft.com/download/details.aspx?id=6812)**

* **[Git for Windows](https://gitforwindows.org/)**

* **[NASM](https://www.nasm.us/)**
  - You need to add the path of nasm.exe to the PATH environment variable

* **[Premake](https://github.com/premake/premake-core/releases)**
  - Used to generate project files from description files

### 1.2 Dependencies

Currently, there is no well-established automated solution for installing dependencies on Windows platform. It is recommended to manually download the source code of each library and compile them statically.

* **[libevent](https://github.com/libevent/libevent/releases/tag/release-2.1.13-stable)**
  - Only version 2.1.13 has been thoroughly tested

* **[FreeType](https://sourceforge.net/projects/freetype/files/freetype2/)**

* **[Irrlicht](https://github.com/mercury233/irrlicht)**
  - This is a modified version of Irrlicht with added Chinese support and other features
  - If using the original Irrlicht, version 1.8 is not supported, you need to use the unreleased 1.9 version (trunk), and input methods and clipboard will not work

* **[libjpeg-turbo](https://github.com/libjpeg-turbo/libjpeg-turbo/releases)**
  - The IJG version of libjpeg is not supported

* **[libpng](https://sourceforge.net/projects/libpng/files/libpng16/)**

* **[zlib](https://github.com/madler/zlib/releases)**

* **[XZ Utils](https://github.com/tukaani-project/xz/releases)**

* **[Lua](https://www.lua.org/download.html)**
  - Only versions 5.3.x and 5.4.x are supported

* **[miniaudio](https://github.com/mackron/miniaudio)**
  - Only version 0.11.26 is supported, and you need to use the `miniaudio_split` version from it

* **[SQLite](https://www.sqlite.org/download.html)**
  - Only the amalgamation version is supported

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

Extract all downloaded dependency libraries to the project root directory and rename them according to the following rules:

* **libevent** → Rename to `event`
  - Copy `premake/event/msvc-event-config.h` to `event/include/event2/`, rename to `event-config.h`
  - Copy `event/WIN32-Code/nmake/evconfig-private.h` to `event/include/`
* **Freetype** → Rename to `freetype`
* **Irrlicht** → Rename to `irrlicht`
* **libjpeg-turbo** → Rename to `jpeg`
  - Copy or rename `jversion.h.in` in `jpeg/src/` to `jversion.h`
* **libpng** → Rename to `png`
  - Copy `png/scripts/pnglibconf.h.prebuilt` to `png/`, rename to `pnglibconf.h`
* **zlib** → Rename to `zlib`
* **XZ Utils** → Rename to `lzma`
* **Lua** → Rename to `lua`
* **miniaudio** → Rename to `miniaudio`
  - Copy the c and h files from `miniaudio/extras/miniaudio_split` to the `miniaudio` folder to replace the original files
* **SQLite** → Rename to `sqlite3` (note that there is a 3 at the end of the name)

### 2.3 Copy Description Files

* Copy all subfolders in the premake folder to the project root directory
  - These folders contain the premake description files needed to compile each dependency library
* Copy all subfolders in the resource folder to the project root directory

## 3. Generate Project and Compile

### 3.1 Generate Project Files

Install premake5.exe and add it to the PATH environment variable, or place it directly in the project root directory, then run:

```bash
premake5 vs2022 --no-miniaudio-support-opus-vorbis
# or vs2026 and other versions
```

This generates the Visual Studio solution file `YGOPro.sln` in the `build` folder, or `YGOPro.slnx` when using `vs2026`.

### 3.2 Directory Structure

After successful configuration, the project directory structure should look like this (some files omitted):

```
├─build
├─event
│  └─include
├─freetype
│  ├─include
│  └─src
├─gframe
├─irrlicht
│  ├─include
│  └─source
│      └─Irrlicht
├─jpeg
│  └─src
├─lua
│  └─src
├─lzma
├─miniaudio
├─ocgcore
├─png
├─script
├─sound
├─sqlite3
├─textures
└─zlib
```

### 3.3 Compile the Project

Open `build/YGOPro.sln` (`build/YGOPro.slnx` for VS2026) in Visual Studio, select `Release` or `Debug` mode, then build the solution.

After compilation, the generated executable will be located in the corresponding `x86`, `x64` or `arm64` subdirectory of `bin/release` or `bin/debug`.

## 4. Running and Debugging

### 4.1 Basic Running

1. Copy the following files from the YGOPro distribution to the project root directory:
   - `cards.cdb`
   - `pics` folder
   - `deck` folder

2. Copy the compiled `YGOPro.exe` to the project root directory

3. Run `YGOPro.exe`

### 4.2 Debug with Visual Studio

In Visual Studio, you can set the working directory to your YGOPro directory for direct debugging.

## 5. Advanced Features

### 5.1 Support for OGG Format Audio

Install the following 4 additional libraries:

* **[ogg](https://github.com/xiph/ogg/releases)**

* **[opus](https://opus-codec.org/downloads/)**

* **[opusfile](https://github.com/xiph/opusfile/releases)**

* **[vorbis](https://github.com/xiph/vorbis/releases)**

Place these libraries in the `miniaudio/external` folder and rename them to `ogg`, `opus`, `opusfile`, `vorbis` respectively.

Then run `premake5` without the `--no-miniaudio-support-opus-vorbis` parameter.

### 5.2 Support for Windows XP

It is no longer supported.

## 6. Common Issues

See [FAQ for Building](https://github.com/Fluorohydride/ygopro/wiki/%E7%BC%96%E8%AF%91%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98)