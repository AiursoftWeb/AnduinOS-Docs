# WPS Office

WPS Office is a suite of office software developed by Kingsoft Office. It is available for Windows, Linux, Android, and iOS.

## Flatpak install (Recommended)

You can install WPS Office via Flatpak by running the following commands in your terminal:

```bash
flatpak install flathub com.wps.Office
```

!!! warning "This package is global version"

    This package is the global version. If you want the Chinese edition, see [WPS Office Chinese edition](#wps-office-chinese-edition).

## System install (manual)

To install WPS Office on AnduinOS, you can run:

```bash
wget https://wdl1.pcfg.cache.wpscdn.com/wpsdl/wpsoffice/download/linux/11723/wps-office_11.1.0.11723.XA_amd64.deb -O wps.deb
sudo apt install ./wps.deb -y
rm wps.deb
```

!!! warning "The link above may be outdated"

    The link above may be outdated. Please visit the [official website](https://www.wps.com/office/linux/) to get the latest version.

!!! warning "Unable to automatically upgrade this application"

    The above command installs this standalone version manually. If you run `sudo apt upgrade`, it won't upgrade automatically. You will need to manually rerun the above command to upgrade.

    This is because the software provider did not set up an APT repository for automatic updates. You will need to check the official website for updates.

## WPS Office Chinese edition

If you need the native Chinese interface or WPS AI features, download and install the official Chinese edition manually:

1. Open [linux.wps.cn](https://linux.wps.cn/) in your browser.
2. Click **Download Now** (**立即下载**), then choose **64-bit Deb format (For X64)** (**64位 Deb格式 (For X64)**) to download the `.deb` package.
3. Open a terminal, change to your downloads directory (for example `~/Downloads`), and install the package:

```bash
sudo apt install ./wps-office_*_amd64.deb -y
```

## Fix the `missing fonts` issue

WPS may alert you that some fonts are missing. To fix this, you can install the fonts via this [GitHub Repo https://github.com/dv-anomaly/ttf-wps-fonts](https://github.com/dv-anomaly/ttf-wps-fonts).
