# VirtualBox

!!! tip "AnduinOS Verified App - Open Source"

    VirtualBox is an AnduinOS verified app and it runs reliably on AnduinOS, with easy installation and automatic updates.

VirtualBox is a free and open-source virtualization software that allows you to run multiple operating systems on a single host machine. This guide shows how to install VirtualBox on AnduinOS.

To install VirtualBox on AnduinOS, you can run:

```bash
sudo apt update
sudo apt install virtualbox
```

!!! note "Secure Boot and DKMS kernel modules"

    VirtualBox builds kernel modules via DKMS (`vboxdrv`). If UEFI Secure Boot is enabled, make sure your local MOK key is enrolled in **Driver Center → Secure Boot** so the kernel can load the signed VirtualBox modules. See the [Secure Boot Guide](../../../Install/First-Boot-For-Secure-Boot.md) for details.
