# YGOPro Ubuntu 编译指南

## 1. 准备工作

### 1.1 所需软件

* **YGOPro发行版**
  - 用以获取卡片数据库和卡图等资源，其中数据库是必备的
  - 也可根据[卡片数据库](https://github.com/Fluorohydride/ygopro/wiki/%E5%8D%A1%E7%89%87%E6%95%B0%E6%8D%AE%E5%BA%93)说明自行建立卡片数据库

* **Git**

* **build-essential**

* **[Premake](https://github.com/premake/premake-core/releases)**
  - 项目目前只支持Premake构建系统，CMake因无人维护处于不可用状态

### 1.2 依赖库

通过apt安装以下系统依赖库：

```bash
sudo apt install libevent-dev libfreetype6-dev libgl1-mesa-dev libsqlite3-dev libopusfile-dev libvorbis-dev libjpeg-dev libpng-dev zlib1g-dev liblzma-dev
```

需要手动下载源代码并静态编译的依赖库：

* **[Irrlicht](https://github.com/mercury233/irrlicht)**
  - 这是Irrlicht的修改版，增加了中文支持等功能
  - 如使用原版Irrlicht，不支持1.8版本，需使用未发布的1.9版（trunk），且输入法和剪切板将无法使用

* **[Lua](https://www.lua.org/download.html)**
  - 仅支持5.3.x和5.4.x版本
  - 需要使用C++编译而非默认的C编译，因此建议静态编译
  - Ubuntu上也可以通过APT安装`liblua5.4-dev`，但生成项目文件时需要手动指定库名和头文件路径

* **[miniaudio](https://github.com/mackron/miniaudio)**
  - 因项目特点，无法通过APT等包管理器安装，需要静态编译
  - 仅支持0.11.26版本，且需使用其中的 `miniaudio_split` 版本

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

* 将下载的Irrlicht解压到项目根目录，并重命名为 `irrlicht`
* 将下载的Lua解压到项目根目录，并重命名为 `lua`
* 下载miniaudio，并将 `miniaudio/extras/miniaudio_split` 中的c和h文件复制到项目根目录中的 `miniaudio` 文件夹（请手动创建）
* 同时将miniaudio源码中的 `extras/decoders` 复制到项目的 `miniaudio/extras/decoders`，用于 Opus/Vorbis 支持。
* 在Ubuntu 22等较旧的发行版中，可能需要手动下载XZ库的源码，并在premake生成项目文件时添加 `--build-lzma` 参数。

### 2.3 复制描述文件

将premake文件夹内所有子文件夹复制到项目根目录，这些文件夹包含了编译各个依赖库所需的premake描述文件。

```bash
cp -pr premake/* .
cp -pr resource/* .
```

## 3. 生成项目并编译

### 3.1 生成项目文件

下载premake5可执行文件，给予执行权限并运行：

```bash
chmod +x premake5
./premake5 gmake
```

如果你已经从APT安装Lua，改用以下命令，并将其中文件名和路径改为实际值：

```bash
./premake5 gmake --no-build-lua --lua-lib-name="lua5.4-c++" --lua-include-dir="/usr/include/lua5.4/" 
```

这将在build文件夹中生成Makefile。

### 3.2 目录结构

配置成功后，项目目录结构大致如下（部分文件省略）：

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

### 3.3 编译项目

在项目根目录运行：

```bash
cd build
make config=release # 或 make config=debug
```

编译完成后，生成的可执行文件位于 `bin/release` 或 `bin/debug` 目录下。

## 4. 运行与调试

### 4.1 基本运行

1. 从YGOPro发行版中复制以下文件到项目根目录：
   - `cards.cdb`
   - `pics` 文件夹
   - `deck` 文件夹

2. 建立符号链接以便于运行：
    ```bash
    ln -s bin/release/YGOPro ./ygopro
    # 或 ln -s bin/debug/YGOPro ./ygopro
    ```

3. 运行 `./ygopro`

## 5. 常见问题

见 [编译常见问题](https://github.com/Fluorohydride/ygopro/wiki/%E7%BC%96%E8%AF%91%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98)