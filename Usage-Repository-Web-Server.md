Recommended to use a proxy with https.

# Create file manually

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

# Install from repository:

```bash
sudo dnf install spotify-client
```