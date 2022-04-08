## Minimum Hardware Requirements
* The recommended graphical resolution: 1920x1080
* CPU and memory: minimum requirements the same as for your OS
* Graphic Card with OpenGL support
* Serial/USB or network connection if radio control is used

### Supported OS
* Windows 10 (64bit) - tested
* Linux - tested
* MacOS – theoretical, not tested

### Supported Rigs
* all supported by [Hamlib](https://hamlib.github.io/)

### Supported Rotators
* all supported by [Hamlib](https://hamlib.github.io/)

### Third-party software
* [TQSL](http://www.arrl.org/tqsl-download) – optional, needed for LoTW support



## Installation Steps - Users

### Linux
**Prerequisites**

- Installed Trusted QSL (Optional) - ``apt install trustedqsl``

**DEB packages**  are available for amd64, arm64 and armhf platforms via [Ubuntu PPA](https://launchpad.net/~foldyna/+archive/ubuntu/qlog). Ubuntu 20.04, 21.10 and 22.04 (beta) users can use following commands:

`sudo add-apt-repository ppa:foldyna/qlog`

`sudo apt update`

`sudo apt install qlog`

**RPM packages** are available via GitHub [Releases](https://github.com/foldynl/QLog/releases/latest)

**Snap or Flatpak** are not planned at this moment.


### Windows
**Prerequisites**

- Installed [TQSL](http://www.arrl.org/tqsl-download) (Optional)

**WIN64** Installation .exe packages are available via GitHub [Releases](https://github.com/foldynl/QLog/releases/latest).

## Installation Steps - Developers

### Linux
for Debian:

`sudo apt-get -y install qtbase5-dev qtchooser qt5-qmake qtbase5-dev-tools libsqlite3-dev libhamlib++-dev libqt5charts5-dev qttools5-dev-tools libqt5keychain1 qt5keychain-dev qtwebengine5-dev build-essential`

for Fedora:

`dnf install qt5-qtbase-devel qt5-qtwebengine-devel qt5-qtcharts-devel hamlib-devel qtkeychain-qt5-devel`

for all:

`git clone --recurse-submodules https://github.com/foldynl/QLog.git`

`cd  QLog`

for Debian:

`qmake QLog.pro`

for Fedora:

`/usr/bin/qmake-qt5`

for all:

`make`

### Windows

**Prerequisites**

* Visual Studio 2019
* Installed [Qt 5.15.2] for Windows
* Installed [qtkeychain-devel](https://github.com/frankosterfeld/qtkeychain) library and headers 
* Installed [OpenSSL-devel](https://wiki.openssl.org/index.php/Binaries) libraries and headers
* Installed [HamLib-devel](https://github.com/Hamlib/Hamlib/releases/latest) libraries and headers 
* All integrated in QT Creator

To be honest, It is not easy to compile it under Windows but it is possible.