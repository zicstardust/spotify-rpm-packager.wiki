# Compose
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
# Environment Variables
[See Environment Variables](https://github.com/zicstardust/spotify-rpm-packager/wiki/Environment-Variables)

# Host is not an x86_64 architecture
[See Non-x86_64 architecture](https://github.com/zicstardust/spotify-rpm-packager/wiki/Container-Info#non-x86_64-architecture)