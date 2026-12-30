# GIMP

!!! tip "AnduinOS Verified App - Open Source"

    GIMP is an AnduinOS verified app and it runs reliably on AnduinOS, with easy installation and automatic updates.

GIMP is a free and open-source raster graphics editor used for image retouching and editing, free-form drawing, converting between different image formats, and more specialized tasks.

## Flatpak install (Recommended)

You can install GIMP via Flatpak by running the following commands in your terminal:

```bash
flatpak install flathub org.gimp.GIMP
```

## System install

To install GIMP on AnduinOS, you can run:

```bash
sudo apt update
sudo apt install gimp
```

### Make GIMP work like Photoshop (Not for Flatpak version)

For some users, GIMP's interface is not as intuitive as Photoshop. You can make GIMP work like Photoshop by installing the [PhotoGIMP](https://github.com/Diolinux/PhotoGIMP) configuration (GIMP 3.x on AnduinOS 2):

```bash
rm -rf /tmp/PhotoGIMP
git clone --depth 1 https://github.com/Diolinux/PhotoGIMP.git /tmp/PhotoGIMP
mkdir -p ~/.config/GIMP/3.0/
rsync -Aavx --update /tmp/PhotoGIMP/.config/GIMP/3.0/ ~/.config/GIMP/3.0/
rm -rf /tmp/PhotoGIMP
```

After installing PhotoGIMP, you can restart GIMP and it will look like Photoshop.
