# Does it work on Enterprise Linux 8 or 9?

No. Due to the glibc version, Spotify requires a newer version. If you are using Enterprise Linux, use version 10 or higher.

# Dependencies not found in EL 10 (RHEL, Almalinux, Oracle Linux, Rocky Linux, etc)

It is necessary to activate the EPEL repository.


# Dependencies not found in EL 10 (RHEL, Almalinux, Oracle Linux, Rocky Linux, etc)

It is necessary to activate the EPEL repository.

```sh
sudo dnf install epel-release
```

# Local files don't play

Enable built-in FFMPEG Libraries on container

```yml
BUILTIN_FFMPEG: true
```

# No themed window bar in the GNOME desktop environment on Wayland

To fix this, add the following lines to the Flag file:

`~/.config/spotify/spotify-flags.conf`
```conf
--ozone-platform=x11
--disable-features=UseOzonePlatform
```

# Incorrect device scaling factor

Add `--force-device-scale-factor` to the flags file. Default value is `1`.

`~/.config/spotify/spotify-flags.conf`
```conf
#exemple scale factor 1.5
--force-device-scale-factor=1.5
```