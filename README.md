# Comfy Server

A calm, cozy way to look after your home server. Free downloads for every platform.

![Dashboard](screenshots/dashboard.png)

<p>
  <img src="screenshots/servers.png" width="49%" alt="Servers">
  <img src="screenshots/terminal.png" width="49%" alt="Terminal">
</p>

## Download

| Platform | Get it |
|---|---|
| **Windows 11** (x64) | [ComfyServer-Setup-x64.exe](https://github.com/NVMDCorporation/comfy-server-releases/releases/latest/download/ComfyServer-Setup-x64.exe) |
| **Linux** (any distro, Flatpak) | [ComfyServer.flatpak](https://github.com/NVMDCorporation/comfy-server-releases/releases/download/v1.0.11-linux/ComfyServer-1.0.11.flatpak) |
| **Arch / CachyOS** | [comfy-server-1.0.11-1-x86_64.pkg.tar.zst](https://github.com/NVMDCorporation/comfy-server-releases/releases/download/v1.0.11-linux/comfy-server-1.0.11-1-x86_64.pkg.tar.zst) |
| **iPhone, iPad, Mac, Apple TV** | [Join the TestFlight beta](https://testflight.apple.com/join/jc7Qdr5b) |

All versions: [Releases](https://github.com/NVMDCorporation/comfy-server-releases/releases)

### iPhone, iPad, Mac, Apple TV
Install [TestFlight](https://apps.apple.com/app/testflight/id899247664) from the App Store, then open the [beta link](https://testflight.apple.com/join/jc7Qdr5b) on your device and tap **Accept**.

### Windows
Run the Setup file. Windows may show "Windows protected your PC" because the installer isn't code-signed yet: click **More info**, then **Run anyway**.

### Linux (Flatpak)
```
flatpak remote-add --if-not-exists --user flathub https://dl.flathub.org/repo/flathub.flatpakrepo
flatpak install --user ComfyServer-1.0.11.flatpak
flatpak run app.comfyserver.ComfyServer
```
The first install downloads the GNOME runtime from Flathub (about 1 GB).

### Arch / CachyOS
```
sudo pacman -U comfy-server-1.0.11-1-x86_64.pkg.tar.zst
```

## Feedback

Found a bug or have an idea? [Open a report](https://github.com/NVMDCorporation/comfy-server-releases/issues/new/choose). You'll need a free GitHub account.

On iPhone, iPad and Mac you can also send feedback with a screenshot straight from TestFlight.
