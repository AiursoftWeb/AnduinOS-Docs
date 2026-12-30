# Firefox

!!! tip "AnduinOS Verified App - Open Source"

    Firefox is an AnduinOS verified app and it runs reliably on AnduinOS, with easy installation and automatic updates.

Firefox is a free and open-source web browser developed by the Mozilla Foundation. It is available for Windows, macOS, Linux, and Android.

By default, AnduinOS is shipped with Firefox as the default web browser.

You can still install Firefox via Flatpak, but it is not recommended since the system version is better integrated with AnduinOS.

## Flatpak install (Not recommended)

You can install Firefox via Flatpak by running the following commands in your terminal:

```bash
flatpak install flathub org.mozilla.firefox
```

## System install

AnduinOS ships Firefox preinstalled as the `firefox-anduinos` package. If you removed it and want to reinstall the system version:

```bash title="Install Firefox"
sudo apt update
sudo apt install firefox-anduinos
```

## Set Firefox as the default web browser

To set Firefox as the default web browser on AnduinOS, you can run:

```bash title="Set Firefox as the default web browser"
xdg-mime default firefox.desktop x-scheme-handler/http
xdg-mime default firefox.desktop text/html
xdg-mime default firefox.desktop application/xhtml+xml
xdg-mime default firefox.desktop x-scheme-handler/https
```
