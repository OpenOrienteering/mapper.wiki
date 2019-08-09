![Azure DevOps build (dev)](https://img.shields.io/azure-devops/build/OpenOrienteering/Mapper/2/dev.svg?label=build%20%28dev%29&style=for-the-badge&logo=azure-pipelines)
![Azure DevOps test (dev)](https://img.shields.io/azure-devops/tests/OpenOrienteering/Mapper/2/dev.svg?label=tests%20%28dev%29&style=for-the-badge)
![Azure DevOps coverage (dev)](https://img.shields.io/azure-devops/coverage/OpenOrienteering/Mapper/2/dev.svg?label=coverage%20%28dev%29&style=for-the-badge)
![GitHub Last Commit Date (dev)](https://img.shields.io/github/last-commit/openorienteering/mapper.svg?label=Last%20commit%20%28dev%29&style=for-the-badge&logo=github)
![GitHub Pre-Release Date](https://img.shields.io/github/release-date-pre/openorienteering/mapper.svg?label=Pre-release&style=for-the-badge&logo=github)

The OpenOrienteering Mapper and Superbuild Github repositories use continuous integration via Azure Pipelines on:

https://dev.azure.com/OpenOrienteering/Mapper

Builds are triggered automatically for commits to regular branches and for pull requests. Pull requests build results are reported back to Github as "Check" results.

"Collaborators" may trigger builds for pull requests manually from comments with the following command:

~~~
/AzurePipelines run
~~~

## CI Configurations

| Build     |Android       | macOS        | Linux clazy   |Linux coverage|Windows MinGW|Linux MinGW|
|-----------|--------------|--------------|---------------|--------------|-------------|--------------|
| Target OS | Android      | macOS        | Linux         | Linux        | Windows     | Windows      |
|Target Arch| *arm v7, arm64, x86, x86_64* | x64 | x64    | x64          | *x32*, x64  | x64          |
|Host OS image|[macOS 10.13](https://github.com/microsoft/azure-pipelines-image-generation/blob/master/images/macos/macos-10.13-Readme.md)|[macOS 10.13](https://github.com/microsoft/azure-pipelines-image-generation/blob/master/images/macos/macos-10.13-Readme.md)|[Ubuntu 16.04](https://github.com/microsoft/azure-pipelines-image-generation/blob/master/images/linux/Ubuntu1604-README.md)|[Ubuntu 16.04](https://github.com/microsoft/azure-pipelines-image-generation/blob/master/images/linux/Ubuntu1604-README.md)|[Windows Server 2019](https://github.com/microsoft/azure-pipelines-image-generation/blob/master/images/win/Vs2019-Server2019-Readme.md)|[Ubuntu 16.04](https://github.com/microsoft/azure-pipelines-image-generation/blob/master/images/linux/Ubuntu1604-README.md)|
| SDK       | NDK r18b     | XCode 10.1   | Ubuntu        | Ubuntu       | MSYS2       | Ubuntu MinGW |
| Compiler  | clang        | AppleClang   | clazy 1.5     | gcc 5.4.0    | gcc 9.1.0   | gcc 5.3.1    |
| Libraries | Superbuild   | Superbuild   | Superbuild    | Superbuild   | Superbuild  | Superbuild   |
| Qt        | 5.12         | 5.12         | 5.12          | 5.12         | 5.12        | 5.12         |
| Generator |Unix Makefiles|Unix Makefiles|Unix Makefiles | *Ninja*   |*MSYS Makefiles*|Unix Makefiles|
| Config    | Release      | Release    |*RelWith DebInfo*|*Debug+Coverage*| Release   | Release      |
| Sanitzer  | no           | no           | no            | *ubsan*      | no          | no           |
| Tests run | no           | yes          | yes           | yes          | yes         | no           |
| Licensing | Superbuild   | Superbuild   | Superbuild    | Superbuild   | Superbuild  | ---          |
| Packaging | APK          | DMG          | deb           | deb          | ZIP, EXE    | ZIP          |

## Testing the binary artifacts

### Android

The CI build creates an unsigned APK. Before installing to a device, it must be signed. Developers may use their developer certificate, which is usually protected by the passphrase `android`:

~~~
$ SDK_APTH/build-tools/VERSION/apksigner sign --ks ~/.android/debug.keystore install-release-unsigned.apk
~~~

## CI Implementation Notes

CI scripts are stored in the `ci` directory. Each pipeline has some configuration variables which may be edited permanently or when queueing manually.

The Superbuild repository CI build creates "Pipeline Artifacts" with all dependencies for building Mapper for Android arm-v7 (on macOS), macOS, Ubuntu 16.04 and Windows (MinGW). The Mapper repository CI downloads these artifacts, thus limiting the build time to Mapper itself. Tests are run for the native builds (macOS, Ubuntu, Windows). The actual "buildId" of the superbuild pipeline artifacts is a configuration variable in the Mapper pipeline. It should refer to a build which is released to Github (i.e. has its sources published) and is retained on Azure.