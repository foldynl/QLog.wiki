## Minimum Hardware Requirements
* The recommended graphical resolution: 1920x1080
* CPU and memory: minimum requirements the same as for your OS
* Graphic Card with OpenGL support
* Serial/USB or network connection if radio control is used

### Supported OS
* Windows 10 (64bit)
* Linux
* MacOS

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

**DEB packages** for currently supported Ubuntu versions are available for amd64 and arm64 platforms via [Ubuntu PPA](https://launchpad.net/~foldyna/+archive/ubuntu/qlog). Ubuntu users can use following commands:

`sudo add-apt-repository ppa:foldyna/qlog`

`sudo apt update`

`sudo apt install qlog`

**RPM packages** are available via GitHub [Releases](https://github.com/foldynl/QLog/releases/latest)

**Snap or Flatpak** are not planned at this moment.


### Windows
**Prerequisites**

- Installed [TQSL](http://www.arrl.org/tqsl-download) (Optional)

**WIN64** Installation .exe packages are available via GitHub [Releases](https://github.com/foldynl/QLog/releases/latest).

### MacOS

**Prerequisites**

- Installed [TQSL](http://www.arrl.org/tqsl-download) (Optional)

**DMG package** is available via GitHub [Releases](https://github.com/foldynl/QLog/releases/latest)

## Installation Steps - Developers

### Linux
for Debian:

`sudo apt-get -y install qtbase5-dev qtchooser qt5-qmake qtbase5-dev-tools libsqlite3-dev libhamlib++-dev libqt5charts5-dev qttools5-dev-tools libqt5keychain1 qt5keychain-dev qtwebengine5-dev build-essential libqt5serialport5-dev` pkg-config

for Fedora:

`dnf install qt5-qtbase-devel qt5-qtwebengine-devel qt5-qtcharts-devel hamlib-devel qtkeychain-qt5-devel qt5-qtserialport-devel pkg-config`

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
* Installed Qt for Windows
* Installed [qtkeychain-devel](https://github.com/frankosterfeld/qtkeychain) library and headers 
* Installed [OpenSSL-devel](https://wiki.openssl.org/index.php/Binaries) libraries and headers
* Installed [HamLib-devel](https://github.com/Hamlib/Hamlib/releases/latest) libraries and headers 
* All integrated in QT Creator

To be honest, It is not easy to compile it under Windows but it is possible.

### MacOS

In order to build QLog on MacOS, following prerequisites must be satisfied.

1. [Xcode](https://github.com/foldynl/QLog/tree/master#xcode) command line tools
2. [Homebrew](https://brew.sh)
3. [Qt](https://www.qt.io) with QtCreator

##### Xcode

Xcode command line tools can be installed by issuing a command in command terminal:

```
xcode-select --install
```

**N.B.:** This command doesn't install Xcode itself, however It will take some time to download and
 install the tools anyway.



##### MacOS build

Dependencies before building QLog are:

```
 brew install qt6
 brew link qt6 --force
 brew install hamlib
 brew link hamlib --force
 brew install qtkeychain
 brew install dbus-glib
 brew install brotli
 brew install icu4c
```

As soon as the steps above are finished, QLog source can be opened in QtCreator, configured, built and run.
QLog app (qlog.app) from the build artifacts folder can be later copied (`installed`) to `~/Applications` and
accessed via Spotlight search bar.
