# Tags

| Tag | Description |
| :----: |--- |
| [`latest`](https://github.com/zicstardust/spotify-rpm-packager/blob/main/Dockerfile) | Default Tag |


# Registries
| Registry | Full image name | Description |
| :----: | :----: | :----: |
| [`docker.io`](https://hub.docker.com/r/zicstardust/spotify-rpm-packager) | `docker.io/zicstardust/spotify-rpm-packager` | Docker Hub |
| [`ghcr.io`](https://github.com/zicstardust/spotify-rpm-packager/pkgs/container/spotify-rpm-packager) | `ghcr.io/zicstardust/spotify-rpm-packager` | GitHub |


# Supported Architectures

## Container Architectures

Note: The container supports other architectures, but the generated .RPM is x86_64 only.

| Architecture | Available | Tag |
| :----: | :----: | ---- |
| amd64 | ✅ | latest |
| arm64 | ✅ | latest |
| ppc64le | ✅ | latest |
| s390x | ✅ | latest |

## Non-x86_64 architecture

Note: If the host system is not x86_64, it is necessary to install the `qemu-user-static-x86` binary.

Examples:

Debian/Ubuntu:

`sudo apt update && sudo apt install qemu-user-static`

Fedora:

`sudo dnf install qemu-user-static-x86`