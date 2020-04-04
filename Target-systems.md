# Notes on target systems

 * [Windows, macOS and Android packages](#windows-macos-and-android-packages)
 * [Windows and Linux packages on OBS](#windows-and-linux-unstable-packages-on-obs)
 * [Packages in Linux distributions](#packages-in-linux-distributions)
 * [Component version matrix](#component-version-matrix)

## Windows, macOS and Android packages

We provide the following Mapper packages for Windows, macOS and Android via GitHub Releases, built via Azure Pipelines:
- The current stable release.
- `master`: Beta-quality preview of the next patch release, build from the `master` branch.
- `unstable`: Alpha-quality preview of the next feature release, build from the `dev` branch.


## Windows and Linux packages on OBS

We provide the following Mapper packages for Windows and a number of Linux distributions on openSUSE Build Service (OBS):
- `openorienteering-mapper`: The current stable release.
- `openorienteering-mapper-master`: Beta-quality preview of the next patch release, build from the `master` branch.
- `openorienteering-mapper-unstable`: Alpha-quality preview of the next feature release, build from the `dev` branch.

Builds need to be triggered manually by running the sources services for the OBS package.
Changes to the packaging, or source code changes which are to be tested explicitly before being released, can be tested in home:dg0yt:staging.

The published downloads are available here:
- Windows: http://download.opensuse.org/repositories/home:/dg0yt/Windows/ <br />
  ![](https://img.shields.io/website-up-down-green-red/http/download.opensuse.org.svg)
- Linux: from software.opensuse.org ![](https://img.shields.io/website-up-down-green-red/https/software.opensuse.org.svg) <br />
  [openorienteering-mapper](https://software.opensuse.org/download.html?project=home%3Adg0yt&package=openorienteering-mapper) |
  [openorienteering-mapper-master](https://software.opensuse.org/download.html?project=home%3Adg0yt&package=openorienteering-mapper-master) |
  [openorienteering-mapper-unstable](https://software.opensuse.org/download.html?project=home%3Adg0yt&package=openorienteering-mapper-unstable)
  



## Packages in Linux Distributions

[![Packaging status](https://repology.org/badge/vertical-allrepos/openorienteering-mapper.svg)](https://repology.org/metapackage/openorienteering-mapper)

Source: https://repology.org/metapackage/openorienteering-mapper

### Arch Linux

- [Creating packages](https://wiki.archlinux.org/index.php/Creating_packages)
- [Arch Linux package database](https://www.archlinux.org/packages/)
- [Arch User Repository (AUR)](https://aur.archlinux.org/packages/)
  - [Mapper in AUR](https://aur.archlinux.org/packages/openorienteering-mapper/) <br />
    ![](https://img.shields.io/aur/version/openorienteering-mapper.svg)
    ![](https://img.shields.io/aur/votes/openorienteering-mapper.svg)
  - [Mapper (git) in AUR](https://aur.archlinux.org/packages/openorienteering-mapper-git/) <br />
    ![](https://img.shields.io/aur/version/openorienteering-mapper-git.svg)
    ![](https://img.shields.io/aur/votes/openorienteering-mapper-git.svg)


### Debian

- [Debian Packages](https://www.debian.org/distrib/packages)
  - [Mapper in Debian Package Tracker](https://tracker.debian.org/pkg/openorienteering-mapper)
  - [Mapper screenshots page](https://screenshots.debian.net/package/openorienteering-mapper)
  - [Lintian report](https://lintian.debian.org/full/gaudenz@debian.org.html#openorienteering-mapper)
  - [Popularity (popcon)](https://qa.debian.org/popcon.php?package=openorienteering-mapper)
- [Updating debian copyright file with cme](https://github.com/dod38fr/config-model/wiki/Updating-debian-copyright-file-with-cme)

### Fedora

- [Fedora RPM Guide](https://docs.fedoraproject.org/en-US/Fedora_Draft_Documentation/0.1/html/RPM_Guide/)
- [Fedora buildsystem (Koji)](http://koji.fedoraproject.org/koji/index)
- [Fedora packages](https://apps.fedoraproject.org/packages/)
- [Fedora RPM build flags](https://src.fedoraproject.org/rpms/redhat-rpm-config/blob/master/f/buildflags.md)


### Ubuntu

- [Ubuntu Packages](http://packages.ubuntu.com/)
  - [Mapper in Launchpad](https://launchpad.net/ubuntu/+source/openorienteering-mapper)
  - [Mapper screenshots page](https://screenshots.debian.net/package/openorienteering-mapper)

### Slackware

- [Mapper for Slackware 14.2 on SlackBuilds.org](https://slackbuilds.org/repository/14.2/gis/openorienteering-mapper/)


## Component Version Matrix

### Roadmap, v1.0

Target System | CMake       | C++         | Qt          | Poly- clipping | PROJ        |  GDAL       | Remark
--------------|-------------|-------------|-------------|----------------|-------------|-------------|-------------
minimum       | 3.3         | full C++14  | 5.6         | 6.4.2          | 4.9         | 2           |
Superbuild    | 3.x         | full C++14  | 5.12        | >= 6.4.2       | 6.x         | 2.x         | est.

### Unstable builds, v0.9

Target System | CMake       | C++         | Qt          | Poly- clipping | PROJ        |  GDAL       | Remark
--------------|-------------|-------------|-------------|----------------|-------------|-------------|-------------
minimum       | 3.3         | full C++14  | 5.5         | 6.4.2          | 4.9         | 2.0.0       | 
[Android](Android) >= 4.1 | 3.15.3 | NDK r19c | 5.12.5¹ | 6.4.2¹ | 6.2.0¹ | 3.0.1¹ | Azure Pipelines Superbuild
[Arch Linux](#arch-linux) | ![](https://repology.org/badge/version-only-for-repo/arch/cmake.svg) | gcc ![](https://repology.org/badge/version-only-for-repo/arch/gcc.svg)  | ![](https://repology.org/badge/version-only-for-repo/arch/qt.svg)  | ![](https://repology.org/badge/version-only-for-repo/arch/polyclipping.svg) | ![](https://repology.org/badge/version-only-for-repo/arch/proj.svg) | ![](https://repology.org/badge/version-only-for-repo/arch/gdal.svg) | OBS, [AUR](#arch-linux)
[Debian](#debian) 9.0     | 3.7.1  | gcc 6.3.0  | 5.7.1  | 6.1.3a | 4.9.3  | 2.1.2  | OBS
[Debian](#debian) testing | ![](https://repology.org/badge/version-only-for-repo/debian_testing/cmake.svg) | gcc ![](https://repology.org/badge/version-only-for-repo/debian_testing/gcc.svg)  | ![](https://repology.org/badge/version-only-for-repo/debian_testing/qt.svg)  | ![](https://repology.org/badge/version-only-for-repo/debian_testing/polyclipping.svg) | ![](https://repology.org/badge/version-only-for-repo/debian_testing/proj.svg) | ![](https://repology.org/badge/version-only-for-repo/debian_testing/gdal.svg) | OBS
[Debian](#debian) unstable | ![](https://repology.org/badge/version-only-for-repo/debian_unstable/cmake.svg) | gcc ![](https://repology.org/badge/version-only-for-repo/debian_unstable/gcc.svg)  | ![](https://repology.org/badge/version-only-for-repo/debian_unstable/qt.svg)  | ![](https://repology.org/badge/version-only-for-repo/debian_unstable/polyclipping.svg) | ![](https://repology.org/badge/version-only-for-repo/debian_unstable/proj.svg) | ![](https://repology.org/badge/version-only-for-repo/debian_unstable/gdal.svg) | no build
[Fedora](#fedora) 27 (end of life) | 3.9.3  | gcc 7.2.1  | 5.9.1  | 6.4.2  | 4.9.3  | 2.1.4  | OBS
[Fedora](#fedora) 28 (end of life) | 3.11.0 | gcc 8.0.1  | 5.10.1 | 6.4.2  | 4.9.3  | 2.2.4  | OBS
[Fedora](#fedora) 29 | ![](https://repology.org/badge/version-only-for-repo/fedora_29/cmake.svg) | gcc ![](https://repology.org/badge/version-only-for-repo/fedora_29/gcc.svg)  | ![](https://repology.org/badge/version-only-for-repo/fedora_29/qt.svg)  | ![](https://repology.org/badge/version-only-for-repo/fedora_29/polyclipping.svg) | ![](https://repology.org/badge/version-only-for-repo/fedora_29/proj.svg) | ![](https://repology.org/badge/version-only-for-repo/fedora_29/gdal.svg) | OBS
[Fedora](#fedora) 30 | ![](https://repology.org/badge/version-only-for-repo/fedora_30/cmake.svg) | gcc ![](https://repology.org/badge/version-only-for-repo/fedora_30/gcc.svg)  | ![](https://repology.org/badge/version-only-for-repo/fedora_30/qt.svg)  | ![](https://repology.org/badge/version-only-for-repo/fedora_30/polyclipping.svg) | ![](https://repology.org/badge/version-only-for-repo/fedora_30/proj.svg) | ![](https://repology.org/badge/version-only-for-repo/fedora_30/gdal.svg) | OBS
[Fedora](#fedora) Rawhide | ![](https://repology.org/badge/version-only-for-repo/fedora_rawhide/cmake.svg) | gcc ![](https://repology.org/badge/version-only-for-repo/fedora_rawhide/gcc.svg)  | ![](https://repology.org/badge/version-only-for-repo/fedora_rawhide/qt.svg)  | ![](https://repology.org/badge/version-only-for-repo/fedora_rawhide/polyclipping.svg) | ![](https://repology.org/badge/version-only-for-repo/fedora_rawhide/proj.svg) | ![](https://repology.org/badge/version-only-for-repo/fedora_rawhide/gdal.svg) | OBS
FreeBSD 12.0              | ![](https://repology.org/badge/version-only-for-repo/freebsd/cmake.svg) | clang ![](https://repology.org/badge/version-only-for-repo/freebsd/llvm.svg) | ![](https://repology.org/badge/version-only-for-repo/freebsd/qt.svg) | ![](https://repology.org/badge/version-only-for-repo/freebsd/polyclipping.svg) | ![](https://repology.org/badge/version-only-for-repo/freebsd/proj.svg) | ![](https://repology.org/badge/version-only-for-repo/freebsd/gdal.svg) | [Port](https://github.com/freebsd/freebsd-ports/tree/master/graphics/openorienteering-mapper)
macOS                     | 3.15.3 | AppleClang 10.0.0 | 5.12.5¹ | 6.4.2¹ | 6.2.0¹ | 3.0.1¹ | Azure Pipelines Superbuild
openSUSE Leap 42.3 (end of life) | 3.5.2  | gcc 5.3.1  | 5.6.2  |  6.4.2² | 4.9.2  | 2.1.3  | OBS
openSUSE Leap 15.0 (until November 2019) | 3.10.2 | gcc 7.3.1  | 5.9.4  |  6.4.2² | 4.9.3  | 2.2.4  | OBS
openSUSE Leap 15.1 (until November 2020) | 3.10.2 | gcc 7.4.0  | 5.9.7  |  6.4.2² | 4.9.3  | 2.4.1 | OBS
openSUSE Leap 15.2 (under development) | ![](https://repology.org/badge/version-only-for-repo/opensuse_leap_15_2/cmake.svg)  | gcc ![](https://repology.org/badge/version-only-for-repo/opensuse_leap_15_2/gcc.svg)  | ![](https://repology.org/badge/version-only-for-repo/opensuse_leap_15_2/qt.svg) | 6.4.2² | ![](https://repology.org/badge/version-only-for-repo/opensuse_leap_15_2/proj.svg) | ![](https://repology.org/badge/version-only-for-repo/opensuse_leap_15_2/gdal.svg) | OBS
openSUSE Tumbleweed       | ![](https://repology.org/badge/version-only-for-repo/opensuse_tumbleweed/cmake.svg)  | gcc ![](https://repology.org/badge/version-only-for-repo/opensuse_tumbleweed/gcc.svg)  | ![](https://repology.org/badge/version-only-for-repo/opensuse_tumbleweed/qt.svg)  |  6.4.2² | ![](https://repology.org/badge/version-only-for-repo/opensuse_tumbleweed/proj.svg) | ![](https://repology.org/badge/version-only-for-repo/opensuse_tumbleweed/gdal.svg) | OBS
[Slackware](#slackware) 14.2 | ![](https://repology.org/badge/version-only-for-repo/slackware_14_2/cmake.svg) | gcc ![](https://repology.org/badge/version-only-for-repo/slackware_14_2/gcc.svg) | ![](https://repology.org/badge/version-only-for-repo/slackbuilds/qt.svg) (SBo) | ![](https://repology.org/badge/version-only-for-repo/slackbuilds/polyclipping.svg) (SBo) | ![](https://repology.org/badge/version-only-for-repo/slackbuilds/proj.svg) (SBo) | ![](https://repology.org/badge/version-only-for-repo/slackbuilds/gdal.svg) (SBo) | [SlackBuilds.org](#slackware)
[Ubuntu](#ubuntu) Bionic (18.04LTS)   | 3.10.2 | gcc 8.2.0 | 5.9.5  | 6.4.2   | 4.9.3  | 2.2.3  | OBS
[Ubuntu](#ubuntu) Cosmic (18.10)   | 3.12.1 | gcc 8.2.0 | 5.11.1  | 6.4.2   | 5.1.0  | 2.3.2  | OBS
[Ubuntu](#ubuntu) Next (19.04) | ![](https://repology.org/badge/version-only-for-repo/ubuntu_19_04/cmake.svg) | gcc ![](https://repology.org/badge/version-only-for-repo/ubuntu_19_04/gcc.svg)  | ![](https://repology.org/badge/version-only-for-repo/ubuntu_19_04/qt.svg)  | ![](https://repology.org/badge/version-only-for-repo/ubuntu_19_04/polyclipping.svg) | ![](https://repology.org/badge/version-only-for-repo/ubuntu_19_04/proj.svg) | ![](https://repology.org/badge/version-only-for-repo/ubuntu_19_04/gdal.svg) | OBS
Windows MinGW Release | 3.14.5 | gcc 9.1.0 | 5.12.5¹ | 6.4.2¹ | 6.2.0¹ | 3.0.1¹ | Azure Pipelines Superbuild
Windows MinGW Dev | ![](https://repology.org/badge/version-only-for-repo/msys2_mingw/cmake.svg) | gcc ![](https://repology.org/badge/version-only-for-repo/msys2_mingw/gcc.svg)  | ![](https://repology.org/badge/version-only-for-repo/msys2_mingw/qt.svg)  | - | ![](https://repology.org/badge/version-only-for-repo/msys2_mingw/proj.svg) | ![](https://repology.org/badge/version-only-for-repo/msys2_mingw/gdal.svg) | For development on Windows

(Badges for Arch Linux, Debian, Fedora, openSUSE Tumbleed, MSYS2 by https://repology.org)

¹) [OpenOrienteering Superbuild](https://github.com/OpenOrienteering/superbuild) <br />

²) There is no openSUSE package for polyclipping so it is build from source with Mapper.

* More providers, packages, versions: https://repology.org/


### Limited to 0.8.x releases

Target System | CMake       | C++         | Qt          | Poly- clipping | Proj.4      |  GDAL       | Remark
--------------|-------------|-------------|-------------|----------------|-------------|-------------|-------------
[Android](Android) < 4.1 (API level < 16) | 3.7   | gcc 4.9   | 5.6.2 | (6.4.2) | 4.9.3 | 2.2.3  | local superbuild
[Debian](#debian) 8.0                     | 3.0.2 | gcc 4.9.2 | 5.3.2 | 6.1.3a  | 4.8.0 | 1.10.1 | OBS
Linux Mint 18.x (= Ubuntu 16.04)          | 3.2.2 | gcc 5.2.1 | 5.5.1 | 6.1.3a  | 4.9.2 | 1.11.3 | no build
OS X <= 10.7                              | 3.x   | XCode 7.0 | 5.6.2 | (6.4.2) | 4.9.3 | 2.2.3  | local superbuild
[Ubuntu](#ubuntu) 16.04      | 3.5.1  | gcc 5.4.0, gcc 5.3.1  | 5.5.1 | 6.1.3a  | 4.9.2 | 1.11.3 | OBS

* CMake < 3.1 does not support ```CMAKE_CXX_STANDARD```.
* CMake < 3.2 does not support ```BYPRODUCTS``` in ```ADD_CUSTOM_TARGET```. Solved by patch.
* Android: LTS Qt > 5.6 (i.e. 5.9)  requires at least API level 16.
* macOS: LTS Qt > 5.6 (i.e. 5.9)  requires at least macOS 10.10.
* Qt < 5.4 does not provide ```QTimer::singleShot(int msec, const QObject *receiver, PointerToMemberFunction method)```.
* Qt < 5.4 does not provide ```qUtf8Printable(const QString &)```.
* Qt < 5.4 does not provide ```QString::splitRef(...)```.
* Qt < 5.5 does not provide ```qInfo(...)```.
* gcc < 5.0 has incomplete support for C++14.
* gcc 4.9 for Android has incomplete headers (e.g. std::round).
* GDAL < 2 lacks relevant interfaces. (However, building without GDAL would be possible.)


### Limited to 0.6.x releases

Target System | CMake       | C++         | Qt          | Poly- clipping | Proj.4      |  GDAL       | Remark
--------------|-------------|-------------|-------------|----------------|-------------|-------------|-------------
Linux Mint 17.x (= Ubuntu 14.04) | 2.8.12 | gcc 4.8.2 | 5.2.1 | 6.1.3a   | 4.8.0       | 1.10.1      | no build
openSUSE 13.2 | 3.0.2       | gcc 4.8.3   | 5.3.2       | 6.1.3a         | 4.8.0       | -.-.-       | OBS
Ubuntu 14.04  | 2.8.12      | gcc 4.8.2   | 5.2.1       | 6.1.3a         | 4.8.0       | 1.10.1      | OBS

* gcc < 4.9 does not provide C++14 ```std::make_unique```.
* gcc 4.8 strictly implements a "bug in the standard" which forces the creation of temporaries when using uniform initialization in member initialization and thus leading to crashes when accessing these temporaries later (cf. http://stackoverflow.com/questions/25561387/spurious-warning-about-binding-temporary-to-reference-member-in-constructor), observed for [ReplaceSymbolSetOperation constructor](https://github.com/OpenOrienteering/mapper/blob/master/src/gui/symbols/replace_symbol_set_dialog.cpp#L51).
* Qt < 5.3 needs extra treatment in some places.
* Qt < 5.4 does not provide ```QTimer::singleShot(int msec, const QObject *receiver, PointerToMemberFunction method)```.
* Qt < 5.4 does not provide ```qUtf8Printable(const QString &)```.
* Qt < 5.4 does not provide ```QString::splitRef(...)```.
* Qt < 5.5 does not provide ```qInfo(...)```.
* CMake < 3.0 needs a ```windres``` workaround in ```src/CMakeLists.txt``` when locally cross-compiling for windows.
* CMake < 3.1 does not support ```CMAKE_CXX_STANDARD```.
* CMake < 3.2 does not support ```BYPRODUCTS``` in ```ADD_CUSTOM_TARGET```.
* The Android APKs are built with qmake in Qt Creator, but CMake is used to build dependencies.
