## Common Issues

### Dependencies not found in EL 10 (RHEL, Almalinux, Oracle Linux, Rocky Linux, etc)


It is necessary to activate the EPEL repository.

```sh
sudo dnf install epel-release
```

### Local files don't play

Enable built-in FFMPEG Libraries on RPM build (`BUILTIN_FFMPEG`=true)

#### Alternative:
- Enable [rpmfusion-free](https://rpmfusion.org/Configuration)
- Install compat-ffmpeg4 and ffmpeg-libs:
```sh
sudo dnf install compat-ffmpeg4 ffmpeg-libs --allowerasing
```

### No themed window bar in the GNOME desktop environment on Wayland

To fix this, add the following lines to the Flag file:

`~/.config/spotify/spotify-flags.conf`
```conf
--ozone-platform=x11
--disable-features=UseOzonePlatform
```

### Incorrect device scaling factor

Add `--force-device-scale-factor` to the flags file. Default value is `1`.

`~/.config/spotify/spotify-flags.conf`
```conf
#exemple scale factor 1.5
--force-device-scale-factor=1.5
```