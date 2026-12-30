# Termius

Termius is a proprietary cross-platform SSH, SFTP, and terminal client for Windows, macOS, Linux, iOS, and Android. *(If you are looking for the open-source terminal emulator formerly known as Terminus, it was renamed to [Tabby](https://tabby.sh/).)*

## Flatpak install (Recommended)

You can install Termius via Flatpak by running the following command in your terminal:

```bash
flatpak install flathub com.termius.Termius
```

## System install

To install Termius on AnduinOS, you can run:

```bash
link=https://www.termius.com/download/linux/Termius.deb
wget $link -O termius.deb
sudo apt install ./termius.deb -y
rm termius.deb
```
