A tool that automates the creation of RPM packages for Spotify. It downloads the latest Spotify release from Debian Repository or Snapcraft, applies necessary adjustments for system compatibility, and bundles everything into a clean RPM package ready for installation on RPM-based Linux distributions such as Fedora and RHEL derivatives.

Includes a repository web server for automatic Spotify updates.

This package includes enhancements and fixes compared to the official .DEB:
- Built-in FFMPEG libraries for playing local files
- Persistent flags configuration file
- Persistent environment variables configuration file
- Scalable desktop icon
- Defaults flags and environment variables to improve Fedora/RHEL compatibility
