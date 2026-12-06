## Minimum Hardware Requirements
* Recommended display resolution: 1920 × 1080
* CPU and memory: the same minimum requirements as the operating system
* Graphics support for OpenGL
* Serial/USB or network connection if radio control is used

### Supported OS
* Linux
* Windows 10/11 (64-bit)
* macOS (DMG builds are available)

### Supported Rigs
* all supported by [Hamlib](https://hamlib.github.io/)
* all supported by [Omnirig v1](https://www.dxatlas.com/omnirig/) (Windows only)
* all supported by [Omnirig v2](https://www.hb9ryz.ch/omnirig/) (Windows only)
* all supported by [TCI](https://eesdr.com/en/)
* all supported by [FLrig](http://www.w1hkj.com/flrig-help/supported_transceivers.html)

### Supported Rotators
* all supported by [Hamlib](https://hamlib.github.io/)
* all supported by [PSTRotator](https://pstrotator.com/)

### Supported Keyers

- [CWDaemon](https://cwdaemon.sourceforge.net/)
- [fldigi](http://www.w1hkj.com/)
- Morse Over CAT
- WinKey v1/v2 compatible hardware

### Supported Secure Password Storage
* Linux: a system keyring such as GNOME Keyring or KWallet, depending on the desktop and package
* Windows: Windows Credential Store
* macOS: macOS Keychain

### Third-party software

* [TrustedQSL](http://www.arrl.org/tqsl-download) – optional, needed for LoTW uploads; included in the Flatpak package

## Installation Steps - Users

### Linux

Use the Ubuntu PPA or Fedora repository for native installation on those distributions. Flatpak or AppImage are the recommended alternative for other distributions.

**Ubuntu — maintainer PPA**

DEB packages for amd64 and arm64 are available from the [QLog PPA](https://launchpad.net/~foldyna/+archive/ubuntu/qlog). Check the PPA for available Ubuntu releases.

```bash
sudo add-apt-repository ppa:foldyna/qlog
sudo apt update
sudo apt install qlog
```

**Fedora — distribution repository or GitHub Releases**

```bash
sudo dnf install qlog
```

Alternatively, install an RPM from [GitHub Releases](https://github.com/foldynl/QLog/releases/latest) matching the Fedora release and architecture. See the [Fedora package page](https://packages.fedoraproject.org/pkgs/qlog/qlog/) for repository versions.

**Flatpak — Flathub**

Install QLog from [Flathub](https://flathub.org/apps/io.github.foldynl.QLog). With Flathub configured:

```bash
flatpak install flathub io.github.foldynl.QLog
```

The Flatpak package includes TrustedQSL.

**AppImage and RPM packages**

AppImage builds and RPM packages are available from [GitHub Releases](https://github.com/foldynl/QLog/releases/latest). Choose an artifact matching the distribution and architecture. To run an AppImage, make the downloaded file executable and launch it.

**Other distribution packages**

| Distribution | Installation |
| --- | --- |
| [Debian forky](https://packages.debian.org/forky/qlog) | `sudo apt install qlog` |
| [openSUSE Tumbleweed](https://software.opensuse.org/package/QLog) | `sudo zypper install QLog` |

These packages are maintained by their respective distributions. Further packaging options are listed in [[Unofficial Repositories]] and on [Repology](https://repology.org/project/qlog/versions).

**LoTW uploads**

Install [TrustedQSL](http://www.arrl.org/tqsl-download) separately unless it is included in the selected package:

- Ubuntu and Debian: `sudo apt install trustedqsl`
- Fedora: `sudo dnf install trustedqsl`

### Windows

Download the 64-bit installer from [GitHub Releases](https://github.com/foldynl/QLog/releases/latest).

**Prerequisites**

- Install the [Microsoft Visual C++ Redistributable for x64](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170#latest-supported-redistributable-version).
- Install [TrustedQSL](http://www.arrl.org/tqsl-download) if LoTW uploads are used.
- Install [OmniRig v1](https://www.dxatlas.com/omnirig/) or [v2](https://www.hb9ryz.ch/omnirig/) only if the corresponding rig-control backend is selected.

### macOS

DMG builds are published in [aa5sh/QLog Releases](https://github.com/aa5sh/QLog/releases). Build and packaging issues for those DMGs should be reported to their maintainer.

For installation or packaging problems with distribution or community builds, contact the package maintainer.

After installation, continue with [[Initial Setup]] to configure station and device profiles.

## Installation Steps - Developers

QLog uses C++11, Qt5 or Qt6, and qmake. The build instructions are maintained in [Building QLog](https://github.com/foldynl/QLog/blob/master/BUILDING.md) in the source repository:

- [Dependencies](https://github.com/foldynl/QLog/blob/master/BUILDING.md#dependencies)
- [Linux](https://github.com/foldynl/QLog/blob/master/BUILDING.md#linux) — Debian, Ubuntu and Fedora dependencies; configuration and compilation in a separate build directory
- [Windows](https://github.com/foldynl/QLog/blob/master/BUILDING.md#windows) — MSVC and Qt6, dependency paths, Qt Creator and command-line builds
- [macOS](https://github.com/foldynl/QLog/blob/master/BUILDING.md#macos) — Xcode command line tools, Homebrew and Qt Creator
- [qmake options](https://github.com/foldynl/QLog/blob/master/BUILDING.md#qmake-options) — library paths, Hamlib version overrides and installation prefix

For container builds, AppImage and RPM packaging, and Windows installer generation, see [Packaging](https://github.com/foldynl/QLog/blob/master/packaging/README.md).

### macOS development builds

For local macOS builds, add `QLOG_MACOS_ADHOC_SIGN=1` to the qmake arguments in Qt Creator or on the command line to enable automatic ad hoc signing. This allows macOS to authorize native alert notifications. Signing is disabled by default and requires no certificate.

Re-run qmake and rebuild after changing the option. When enabled, `qlog.app` is signed after each link.

To sign an existing build manually, run these commands from its build directory:

```bash
codesign --force --sign - qlog.app
codesign --verify --strict --verbose=2 qlog.app
open qlog.app
```
