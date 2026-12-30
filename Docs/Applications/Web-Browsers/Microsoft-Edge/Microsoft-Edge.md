# Microsoft Edge

Microsoft Edge is a web browser developed by Microsoft. It was first released for Windows 10 and Xbox One in 2015, and later for Android and iOS in 2017. It is the default web browser on Windows 10 and is designed to be fast, secure, and easy to use.

## Flatpak install (Recommended)

You can install Microsoft Edge via Flatpak by running the following commands in your terminal:

```bash
flatpak install flathub com.microsoft.Edge
```

## System install

To install Microsoft Edge on AnduinOS, you can run:

```bash title="Install Microsoft Edge"
wget https://go.microsoft.com/fwlink?linkid=2149051 -O microsoft-edge-stable.deb
sudo apt install ./microsoft-edge-stable.deb -y
rm microsoft-edge-stable.deb
```

The official `.deb` package automatically configures Microsoft's APT repository so future updates arrive with `sudo apt upgrade`.

## Set Microsoft Edge as the default web browser

To set Microsoft Edge as the default web browser on AnduinOS, you can run:

```bash title="Set Microsoft Edge as the default web browser"
xdg-mime default microsoft-edge.desktop x-scheme-handler/http
xdg-mime default microsoft-edge.desktop text/html
xdg-mime default microsoft-edge.desktop application/xhtml+xml
xdg-mime default microsoft-edge.desktop x-scheme-handler/https
```
