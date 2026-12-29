# PixPin Ubuntu Releases

Public binary distribution channel for **PixPin Ubuntu** (Ubuntu 26.04 LTS / GNOME Shell 50 Wayland).

> This repository hosts compiled `.deb` packages and `SHA256SUMS` only (zero source code).

## Install / Upgrade (Ubuntu 26.04 amd64)

Download `pixpin-ubuntu_<version>_amd64.deb` and `SHA256SUMS` from the [Latest Release](https://github.com/wodaixin/pixpin-ubuntu-releases/releases/latest):

```bash
sha256sum -c SHA256SUMS
sudo apt install ./pixpin-ubuntu_*_amd64.deb
```

### First-Time Desktop Setup
```bash
systemctl --user daemon-reload
systemctl --user enable --now pixpin-ubuntu.service
gnome-extensions enable pixpin-bridge@local
/usr/share/pixpin-ubuntu/scripts/install-hotkeys.sh
```

In-app updates check `https://api.github.com/repos/wodaixin/pixpin-ubuntu-releases/releases/latest` anonymously (no token required, zero telemetry) and verify downloads against `SHA256SUMS`.
