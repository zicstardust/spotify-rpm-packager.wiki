A tool that automates the creation of RPM packages for Spotify. It downloads the latest Spotify release from debian repository, applies necessary adjustments for system compatibility, and bundles everything into a clean RPM package ready for installation on RPM-based Linux distributions such as Fedora and RHEL derivatives.

Includes a repository web server for automatic Spotify updates.

This package includes enhancements and fixes compared to the official .DEB:
- Built-in FFMPEG libraries for playing local files
- Persistent flags configuration file
- Persistent environment variables configuration file
- Scalable desktop icon
- Defaults flags and environment variables to improve Fedora/RHEL compatibility

# Container

## Tags

| Tag | Description |
| :----: |--- |
| [`latest`](https://github.com/zicstardust/spotify-rpm-packager/blob/main/dockerfile) | Default Tag |


## Registries
| Registry | Full image name | Description |
| :----: | :----: | :----: |
| [`docker.io`](https://hub.docker.com/r/zicstardust/spotify-rpm-packager) | `docker.io/zicstardust/spotify-rpm-packager` | Docker Hub |
| [`ghcr.io`](https://github.com/zicstardust/spotify-rpm-packager/pkgs/container/spotify-rpm-packager) | `ghcr.io/zicstardust/spotify-rpm-packager` | GitHub |


## Supported Architectures

### Container Architectures

Note: The container supports other architectures, but the generated .RPM is x86_64 only.

| Architecture | Available | Tag |
| :----: | :----: | ---- |
| amd64 | ✅ | latest |
| arm64 | ✅ | latest |
| ppc64le | ✅ | latest |
| s390x | ✅ | latest |

### Non-x86_64 architecture

Note: If the host system is not x86_64, it is necessary to install the `qemu-user-static-x86` binary.

Examples:

Debian/Ubuntu:

`sudo apt update && sudo apt install qemu-user-static`

Fedora:

`sudo dnf install qemu-user-static-x86`
