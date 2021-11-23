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

## Installation Steps - Developers

### Linux
TBD

### Windows
TBD

## Installation Steps - Users

### Linux

`sudo apt-get -y install qtbase5-dev libsqlite3-dev libhamlib++-dev libqt5charts5-dev qt5-default qttools5-dev-tools libqt5keychain1 qt5keychain-dev qtwebengine5-dev `

`qmake QLog.pro`

`make`

### Windows
TBD