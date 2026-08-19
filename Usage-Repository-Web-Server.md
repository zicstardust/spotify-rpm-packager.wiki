Recommended to use a proxy with https.

# Method 1: Generate .repo file

Set the `REPO_FILE_URL` environment variable to the URL (including the protocol). For this example, `https://spotify.example.com`

When the `REPO_FILE_URL` environment variable is set, the `spotify-unofficial.repo` file is generated at the root of the repository.

File generation can be customized [using other environment variables](https://github.com/zicstardust/spotify-rpm-packager/wiki/Environment-Variables#web-repository-configuration).

### Install the repository:
### DNF5
``` sh
sudo dnf install dnf5-plugins
sudo dnf config-manager addrepo --from-repofile=https://spotify.example.com/spotify-unofficial.repo
```

#### DNF5 (If repository authentication is enabled)
``` sh
sudo dnf install dnf5-plugins
sudo dnf config-manager addrepo --from-repofile=https://${REPO_AUTHENTICATION_USER}:${REPO_AUTHENTICATION_PASSWORD}@spotify.example.com/spotify-unofficial.repo
```

### DNF4
``` sh
sudo dnf install 'dnf-command(config-manager)'
sudo dnf config-manager --add-repo https://spotify.example.com/spotify-unofficial.repo
```

#### DNF4 (If repository authentication is enabled)
``` sh
sudo dnf install 'dnf-command(config-manager)'
sudo dnf config-manager --add-repo https://${REPO_AUTHENTICATION_USER}:${REPO_AUTHENTICATION_PASSWORD}@spotify.example.com/spotify-unofficial.repo
```

# Method 2: Create file manually

`/etc/yum.repos.d/spotify-unofficial.repo`
``` conf
[spotify]
name=Spotify Unofficial Repository - Stable - x86_64
baseurl=http://127.0.0.1/$releasever/x86_64/stable
#username=REPO_USER
#password=REPO_PASSWORD
enabled=1
gpgcheck=1
gpgkey=http://127.0.0.1/gpg
#gpgkey=http://REPO_USER:REPO_PASSWORD@127.0.0.1/gpg

[spotify-testing]
name=Spotify Unofficial Repository - Testing - x86_64
baseurl=http://127.0.0.1/$releasever/x86_64/testing
#username=REPO_USER
#password=REPO_PASSWORD
enabled=0
gpgcheck=1
gpgkey=http://127.0.0.1/gpg
#gpgkey=http://REPO_USER:REPO_PASSWORD@127.0.0.1/gpg

[spotify-source]
name=Spotify Unofficial Repository - Stable - Source
baseurl=http://127.0.0.1/$releasever/source/stable
#username=REPO_USER
#password=REPO_PASSWORD
enabled=0
gpgcheck=1
gpgkey=http://127.0.0.1/gpg
#gpgkey=http://REPO_USER:REPO_PASSWORD@127.0.0.1/gpg


[spotify-testing-source]
name=Spotify Unofficial Repository - Testing - Source
baseurl=http://127.0.0.1/$releasever/source/testing
#username=REPO_USER
#password=REPO_PASSWORD
enabled=0
gpgcheck=1
gpgkey=http://127.0.0.1/gpg
#gpgkey=http://REPO_USER:REPO_PASSWORD@127.0.0.1/gpg
```

# Install spotify from repository

```bash
sudo dnf install spotify-client
```