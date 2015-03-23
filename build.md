## fedora 18 x86-64

```bash
sudo yum install git gcc gcc-c++ make premake freetype-devel libevent-devel sqlite-devel http://dl.fedoraproject.org/pub/fedora/linux/releases/17/Everything/x86_64/os/Packages/i/irrXML-1.2-11.fc17.x86_64.rpm http://dl.fedoraproject.org/pub/fedora/linux/releases/17/Everything/x86_64/os/Packages/i/irrXML-devel-1.2-11.fc17.x86_64.rpm http://dl.fedoraproject.org/pub/fedora/linux/releases/17/Everything/x86_64/os/Packages/i/irrlicht-1.7.2-11.fc17.x86_64.rpm http://dl.fedoraproject.org/pub/fedora/linux/releases/17/Everything/x86_64/os/Packages/i/irrlicht-devel-1.7.2-11.fc17.x86_64.rpm

git clone https://github.com/Fluorohydride/ygopro.git
cd ygopro
premake4 gmake
cd build

wget http://www.lua.org/ftp/lua-5.2.1.tar.gz
tar vfx lua-5.2.1.tar.gz
cd lua-5.2.1
sudo cp src/* /usr/include/
make linux
sudo make install
cd ..

make
```
## Arch Linux x86-64

```bash
sudo pacman -S gcc make premake freetype2 libevent sqlite irrlicht lua git
git clone https://github.com/Fluorohydride/ygopro.git
cd ygopro
premake4 gmake
make -Cbuild
```
grame is in bin/debug
