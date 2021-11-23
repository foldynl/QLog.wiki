## Minimum Hardware Requirements
* The recommended graphical resolution: 1920x1080
* CPU and memory: minimum requirements the same as for your OS
* Serial connection if radio control is used

### Supported OS:
* Windows 10 (64bit) - tested
* Linux - tested
* MacOS – theoretical, not tested

### Supported Rigs:
* all supported by Hamlib (https://hamlib.github.io/)

### Supported Rotators:
* all supported by Hamlib (https://hamlib.github.io/)

### Third-party software
* TQSL – optional, needed for LoTW support (http://www.arrl.org/tqsl-download)



## Installation Steps - Users

### Linux
**Prerequisites**

- Installed Trusted QSL (Optional)

Ubuntu's PPA repository will be available soon. RPM package are planned in a next version. Snap or Flatpak are not planned at this moment.

### Windows
**Prerequisites**

- Installed Trusted QSL (Optional)

Installation .exe package will be available for every release - only 64bit version.

## Installation Steps - Developers

### Linux

`sudo apt-get -y install qtbase5-dev libsqlite3-dev libhamlib++-dev libqt5charts5-dev qt5-default qttools5-dev-tools libqt5keychain1 qt5keychain-dev qtwebengine5-dev `

`qmake QLog.pro`

`make`

### Windows

**Prerequisites**

* Visual Studio 2015
* Installed Qt 5.12 for Windows
* Installed qtkeychain-devel library and headers (https://github.com/frankosterfeld/qtkeychain)
* Installed OpenSSL-devel libraries and headers (https://wiki.openssl.org/index.php/Binaries)
* Installed HamLib-devel libraries and headers (https://github.com/Hamlib/Hamlib/releases/latest)
* All integrated in QT Creator

To be honest, It is not easy to compile it under Windows but it is possible.