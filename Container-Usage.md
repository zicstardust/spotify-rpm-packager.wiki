## Usage
### Compose
``` yml
services:
  spotify-rpm:
    container_name: spotify-rpm-packager
    image: docker.io/zicstardust/spotify-rpm-packager:latest
    restart: on-failure
    privileged: True
    environment:
      TZ: America/New_York
    ports:
      - 80:80
    volumes:
      - <path to Repository/RPMs output>:/data
      - <path to GPG key>:/gpg-key #Required to backup generate GPG key
      #- <path to logs>:/logs #Nginx logs - Opcional
```

### Environment variables

| variables | Function | Default | Exemple |
| :----: | --- | --- | --- |
| `TZ` | Set Timezone | | |
| `PUID` | Set UID | 1000 | |
| `PGID` | Set GID | 1000 | |
| `INTERVAL` | Set the interval to check for updates and generate the next RPM. | `1d` | `1d - 1 day`<br/>`10m - 10 minutes`<br/>`1w - 1 week`<br/>`65s - 65 seconds`<br/>`false - exit container after build` |
| `DISABLE_WEB_SERVER` | Disable web server repository | `false` | |
| `KEEP_VERSIONS` | Number of RPM versions saved. If value is `0`, keep all | `2` | |
| `BUILD` | Set for which distros the RPM will be generated. Separated by `,` | `el10` | [Look at the set BUILD section](#set-build) |
| `GPG_NAME` | Your GPG key Name | | [Look at the GPG Sign section](#gpg-sign) |
| `GPG_EMAIL` | Your GPG key E-mail | | [Look at the GPG Sign section](#gpg-sign) |
| `STABLE_BUILDS` | RPM Spotify Stable builds | `true` | |
| `TESTING_BUILDS` | RPM Spotify Testing builds | `false` | |
| `SRPMS_BUILDS` | SRPMS builds | `false` | |
| `BUILTIN_FFMPEG` | Built-in FFMPEG Libraries | `true` | |
| `PORT` | Repository Web Server Port  | `80` | |
| `SERVER_NAME` | Restrict web server hostname | | `spotify.exemple.com` |
| `REPO_USER` | Authentication Repository - User | | |
| `REPO_PASSWORD` | Authentication Repository - Password | | |
| `LOG_DEBUG` | Verbose log  | `false` | |
| `ENTERPRISE_LINUX_BACKEND` | Backend RPM build to EL builds  | `alma` | [Look at the set ENTERPRISE_LINUX_BACKEND section](#set-enterprise_linux_backend) |


#### Set BUILD
| Value | Function | 
| :----: | --- | 
| `fc<version>` | Generate RPM for fedora, exemple `fc43` to Fedora 43 |
| `fcrawhide` | Generate RPM for fedora rawhide |
| `el<version>` | Generate RPM for RHEL like, exemple `el10` to RHEL 10 like  |


#### Set ENTERPRISE_LINUX_BACKEND
| Value | Function | 
| :----: | --- | 
| `alma` | Alma Linux |
| `almalinux-kitten` | Alma Linux Kitten |
| `rocky` | Rocky Linux |
| `centos-stream` | CentOS Stream |

#### GPG Sign
To sign RPMs, it is necessary to set `GPG_NAME` and `GPG_EMAIL` environment variables.

The key will be imported from `/gpg-key/private.pgp` and `/gpg-key/public.pgp`.

If they do not exist, a new key will be created and exported to the `/gpg-key/private.pgp` and `/gpg-key/public.pgp`.