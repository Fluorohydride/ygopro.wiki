# YGOPro Windows 编译指南

## 1. 准备工作

### 1.1 所需软件

* **YGOPro发行版**
  - 用以获取卡片数据库和卡图等资源，其中数据库是必备的
  - 也可根据[数据库说明](https://github.com/Fluorohydride/ygopro/wiki/%E5%8D%A1%E7%89%87%E6%95%B0%E6%8D%AE%E5%BA%93)自行建立卡片数据库

* **[Visual Studio](https://visualstudio.microsoft.com/zh-hans/vs/community/)**
  - 支持 Visual Studio 2015 及更高版本
  - 安装时请勾选**使用 C++ 的桌面开发**组件

* **[DirectX SDK](https://www.microsoft.com/zh-cn/download/details.aspx?id=6812)**

* **[Git for Windows](https://gitforwindows.org/)**

* **[NASM](https://www.nasm.us/)**
  - 需要将nasm.exe所在路径添加到PATH环境变量中

* **[Premake](https://github.com/premake/premake-core/releases)**
  - 用于从描述文件生成工程文件

### 1.2 依赖库

Windows平台下依赖库的安装目前缺乏完善的自动化方案，建议手动下载各库源代码并进行静态编译。

* **[libevent](https://github.com/libevent/libevent/releases/tag/release-2.1.13-stable)**
  - 仅2.1.13版本经过充分测试

* **[FreeType](https://sourceforge.net/projects/freetype/files/freetype2/)**

* **[Irrlicht](https://github.com/mercury233/irrlicht)**
  - 这是Irrlicht的修改版，增加了中文支持等功能
  - 如使用原版Irrlicht，不支持1.8版本，需使用未发布的1.9版（trunk），且输入法和剪切板将无法使用

* **[libjpeg-turbo](https://github.com/libjpeg-turbo/libjpeg-turbo/releases)**
  - 不支持IJG版libjpeg

* **[libpng](https://sourceforge.net/projects/libpng/files/libpng16/)**

* **[zlib](https://github.com/madler/zlib/releases)**

* **[XZ Utils](https://github.com/tukaani-project/xz/releases)**

* **[Lua](https://www.lua.org/download.html)**
  - 仅支持5.3.x和5.4.x版本

* **[miniaudio](https://github.com/mackron/miniaudio)**
  - 仅支持0.11.26版本，且需使用其中的 `miniaudio_split` 版本

* **[SQLite](https://www.sqlite.org/download.html)**
  - 仅支持amalgamation版本

## 2. 获取源代码

### 2.1 克隆代码仓库

使用Git克隆代码仓库，确保包含所有子模块：

```bash
# 完整克隆代码及子模块（推荐方式）
git clone --recursive https://github.com/Fluorohydride/ygopro.git
cd ygopro

# 或分步操作
git clone https://github.com/Fluorohydride/ygopro.git
cd ygopro
git submodule update --init

# 切换子模块到正确分支
cd ocgcore
git checkout master 
cd ..
cd script
git checkout master 
cd ..
```

### 2.2 安装依赖库

将下载的所有依赖库解压至项目根目录，并按照以下规则命名：

* **libevent** → 重命名为 `event`
  - 将 `premake/event/msvc-event-config.h` 复制到 `event/include/event2/`，重命名为 `event-config.h`
  - 将 `event/WIN32-Code/nmake/evconfig-private.h` 复制到 `event/include/`
* **Freetype** → 重命名为 `freetype`
* **Irrlicht** → 重命名为 `irrlicht`
* **libjpeg-turbo** → 重命名为 `jpeg`
  - 将 `jpeg/src/` 中的 `jversion.h.in` 复制或重命名为 `jversion.h`
* **libpng** → 重命名为 `png`
  - 将 `png/scripts/pnglibconf.h.prebuilt` 复制到 `png/`，重命名为 `pnglibconf.h`
* **zlib** → 重命名为 `zlib`
* **XZ Utils** → 重命名为 `lzma`
* **Lua** → 重命名为 `lua`
* **miniaudio** → 重命名为 `miniaudio`
  - 将 `miniaudio/extras/miniaudio_split` 中的c和h文件复制到 `miniaudio` 文件夹替换原文件
* **SQLite** → 重命名为 `sqlite3`（注意名称末尾有3）

### 2.3 复制描述文件

* 将premake文件夹内所有子文件夹复制到项目根目录
  - 这些文件夹包含了编译各个依赖库所需的premake描述文件
* 将resource文件夹内所有子文件夹复制到项目根目录

## 3. 生成项目并编译

### 3.1 生成项目文件

安装premake5.exe并添加到PATH环境变量，或直接放到项目根目录，然后运行：

```bash
premake5 vs2022 --no-miniaudio-support-opus-vorbis
# 或 vs2026 等其他版本
```

这将在 `build` 文件夹中生成Visual Studio解决方案文件 `YGOPro.sln`；使用 `vs2026` 时生成的是 `YGOPro.slnx`。

### 3.2 目录结构

配置成功后，项目目录结构大致如下（部分文件省略）：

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

### 3.3 编译项目

在Visual Studio中打开 `build/YGOPro.sln`（VS2026 为 `build/YGOPro.slnx`），选择 `Release` 或 `Debug` 模式，然后生成解决方案。

编译完成后，生成的可执行文件位于 `bin/release` 或 `bin/debug` 下对应的 `x86`、`x64` 或 `arm64` 子目录中。

## 4. 运行与调试

### 4.1 基本运行

1. 从YGOPro发行版中复制以下文件到项目根目录：
   - `cards.cdb`
   - `pics` 文件夹
   - `deck` 文件夹

2. 将编译生成的 `YGOPro.exe` 复制到项目根目录

3. 运行 `YGOPro.exe`

### 4.2 使用Visual Studio调试

在Visual Studio中可以设置工作目录为你的YGOPro目录，以便直接调试。

## 5. 高级功能

### 5.1 支持OGG格式音频

额外安装以下4个库：

* **[ogg](https://github.com/xiph/ogg/releases)**

* **[opus](https://opus-codec.org/downloads/)**

* **[opusfile](https://github.com/xiph/opusfile/releases)**

* **[vorbis](https://github.com/xiph/vorbis/releases)**

将这些库分别放在 `miniaudio/external` 文件夹下，并重命名为 `ogg`, `opus`, `opusfile`, `vorbis`。

然后在运行 `premake5` 时去掉 `--no-miniaudio-support-opus-vorbis` 参数即可。

### 5.2 支持Windows XP

现已不再支持。

## 6. 常见问题

见 [编译常见问题](https://github.com/Fluorohydride/ygopro/wiki/%E7%BC%96%E8%AF%91%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98)
