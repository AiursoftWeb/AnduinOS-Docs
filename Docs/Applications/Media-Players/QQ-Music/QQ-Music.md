# QQ Music

QQ Music is a music player and streaming service developed by Tencent. It is available on Windows, macOS, Android, and iOS. QQ Music is one of the most popular music streaming services in China.

## Flatpak install (Recommended)

!!! warning "The QQ Music on Flatpak may be outdated"

    This repository maintainer is inactive, so it may be outdated sometime.

You can install QQ Music via Flatpak by running the following commands in your terminal:

```bash
flatpak install flathub com.qq.QQmusic
```

## System install (manual)

Download the latest Linux `.deb` package from the [official QQ Music download page](https://y.qq.com/download/download.html), then install it from your Downloads directory:

```sh
sudo apt install -y ./qqmusic_*.deb
rm ./qqmusic_*.deb
```

!!! warning "Manual updates required"

    This installs a standalone `.deb` package without an APT repository, so `sudo apt upgrade` will not update it automatically. Download the latest release from the [official website](https://y.qq.com/download/download.html) when updating.

## Third-party repository

If you want to automatically update via `sudo apt upgrade`, you can try adding [wcbing APT Repo](https://packages.wcbing.top/deb/). This is a third-party software repository that is updated more timely. 

If you have not added it before, please follow the steps below:

```sh
curl -O https://packages.wcbing.top/deb/wcbing-keyring.deb
sudo apt install ./wcbing-keyring.deb
rm ./wcbing-keyring.deb
```

Then, you can install via apt:

```sh
sudo apt update
sudo apt install qqmusic
```

!!! warning "This is a third-party repository"

    This is a repository maintained by third-party, and AnduinOS does not make any guarantees for it.

    The author declared that he used index redirection to allow users to download directly from the official distribution of the software, ensuring the security and legality of the source of the software package.

## Wine

There is also a version of QQ Music available for Linux via Wine. This version is not officially supported by Tencent, but it is maintained by the community. It is available in the Deepin Wine repository.

To install QQ Music on AnduinOS, you can run:

```bash
wget -O- https://deepin-wine.i-m.dev/setup.sh | sh
sudo apt install com.qq.music.deepin
```
