# Nextcloud

!!! tip "AnduinOS Verified App - Open Source"

    Nextcloud is an AnduinOS verified app and it runs reliably on AnduinOS, with easy installation and automatic updates.

Nextcloud is a suite of client-server software for creating and using file hosting services. It is functionally similar to Dropbox, although Nextcloud is free and open-source, allowing anyone to install and operate it on a private server. In contrast to proprietary services the open architecture enables users to have full control of their data. The Nextcloud server is written in the PHP and JavaScript scripting languages. It is built on a LAMP stack, which consists of Linux, Apache, MySQL, and PHP. Nextcloud is extensible via a developer-friendly API for applications and plugins and it works with any storage.

## Flatpak install (Recommended)

You can install Nextcloud via Flatpak by running the following commands in your terminal:

```bash
flatpak install flathub com.nextcloud.desktopclient.nextcloud
```

## System install

To install the Nextcloud Desktop Client from the default Ubuntu/AnduinOS repositories, run:

```bash
sudo apt-get update
sudo apt-get install -y nextcloud-desktop nautilus-nextcloud
```

That's it. You can now start using Nextcloud on AnduinOS.

To install the Nextcloud CLI client (`nextcloudcmd`) on AnduinOS, run:

```bash
sudo apt-get install -y nextcloud-desktop-cmd
```

And then you can run `nextcloudcmd` to sync your files with Nextcloud server.

## Nextcloud Server

To install Nextcloud Server on AnduinOS, you can follow the official guide at [Nextcloud Installation](../../../Servicing/Nextcloud/Nextcloud.md).
