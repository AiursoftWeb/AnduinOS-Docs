# Dropbox

Dropbox is a file hosting service that offers cloud storage, file synchronization, personal cloud, and client software.

## Flatpak install (Recommended)

You can install Dropbox via Flatpak by running the following commands in your terminal:

```bash
flatpak install flathub com.dropbox.Client
```

## System install

To install Dropbox on AnduinOS, you can run:

```bash
url=https://www.dropbox.com/download?dl=packages/ubuntu/dropbox_2026.05.06_amd64.deb
wget $url -O dropbox.deb
sudo apt install ./dropbox.deb -y
rm dropbox.deb
```

!!! warning "The link above may be outdated"

    The link above may be outdated. Please visit the [official website](https://www.dropbox.com/install-linux) to get the latest version.

!!! warning "Unable to automatically upgrade this application"

    The above command installs this standalone version manually. If you run `sudo apt upgrade`, it won't upgrade automatically. You will need to manually rerun the above command to upgrade.

    This is because the software provider did not set up an APT repository for automatic updates. You will need to check the official website for updates.
