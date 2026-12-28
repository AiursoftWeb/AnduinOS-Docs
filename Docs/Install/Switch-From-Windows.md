# Switch from Windows 10 or Windows 11 to AnduinOS

This guide covers what to check before moving a Windows 10 or Windows 11 PC to AnduinOS 2, what works smoothly, where hard limits exist, and the recommended migration sequence.

AnduinOS 2 is a 64-bit Ubuntu 26.04 LTS-based Linux desktop with a familiar taskbar and Start-menu layout, Flatpak application support, and Btrfs snapshots. It is not Windows, and it does not promise drop-in compatibility with every Windows program or proprietary hardware utility.

## 1. Check software compatibility before erasing Windows

Audit the applications you rely on every week before touching your disk partitions:

| Workload | Typical status on AnduinOS | Notes |
| --- | --- | --- |
| Web browsers, email, chat, video calls | Native Linux versions available | Firefox, Chrome, Edge, Thunderbird, Discord, Telegram, Zoom, and Slack run natively via [Software (Flatpak) or APT](./Installing-Applications.md). |
| Office documents and notes | Native Linux alternatives | LibreOffice, OnlyOffice, WPS Office, and Obsidian handle common formats; complex Microsoft Office macros (VBA) or exact Word/Excel pagination can differ. |
| Cloud storage (OneDrive, Dropbox, Nextcloud) | Built-in mount or Linux clients | Mount [Microsoft OneDrive](../Applications/Internet-Services/OneDrive/OneDrive.md) directly via GNOME Online Accounts or sync locally with third-party clients; [Dropbox](../Applications/Internet-Services/Dropbox/Dropbox.md) and [Nextcloud](../Applications/Internet-Services/Nextcloud/Nextcloud.md) have native Linux apps. |
| Software development | First-class Linux environment | VS Code, JetBrains IDEs, Docker, Podman, .NET, Python, Node.js, Rust, and Go run natively. |
| PC gaming | Broad support via Steam / Proton | Many single-player and Linux-native games run well via [Steam](../Applications/Games/Steam/Steam.md). Multiplayer titles using Windows kernel-level anti-cheat generally do not work on Linux. |
| Adobe Creative Cloud, Microsoft Office desktop, CAD, vendor-locked utilities | Not natively supported | Native alternatives exist (GIMP, Krita, Inkscape, Kdenlive, Blender, FreeCAD), or you can keep Windows in a [virtual machine](../Virtualization/Windows.md) or [dual boot](./Dual-Boot-With-Windows.md). |
| Occasional small Windows `.exe` utilities | Best-effort compatibility | Simple standalone tools may run through the [Windows EXE Runner](../Applications/System/Windows-EXE-Runner/Windows-EXE-Runner.md), but compatibility varies per application. |

If a required work tool, tax/banking plugin, or kernel-level anti-cheat game has no acceptable replacement, keep Windows on a separate disk ([dual boot](./Dual-Boot-With-Windows.md)) or in a [VM](../Virtualization/Windows.md) rather than wiping it immediately.

## 2. Check hardware and firmware

AnduinOS 2 does **not** require TPM 2.0 or a Windows 11-approved CPU generation, so many older 64-bit Windows 10 PCs meet its [system requirements](./System-Requirements.md) (64-bit x86_64 or UEFI/ACPI ARM64 CPU, 4 GB RAM minimum / 8 GB recommended, 25 GiB storage minimum / 50 GiB recommended).

Before installing:

1. Check tested laptops and desktops in the [AnduinOS hardware compatibility catalog](https://www.anduinos.com/Hardware).
2. Confirm your CPU is 64-bit in Windows under **Settings → System → About → System type**. There is no 32-bit x86 installation image.
3. Boot the [Live USB](./Burn-A-USB-Stick.md) without installing first and test Wi-Fi, Bluetooth, audio, webcam, brightness keys, touchpad gestures, and suspend/resume.
4. Note that AnduinOS uses a Wayland desktop session (with XWayland for older X11 apps) and does not ship an Xorg session. If you use an NVIDIA GPU, review [Install NVIDIA Drivers](./Install-Nvidia-Drivers.md).

## 3. Back up files and prepare Windows

Even if you plan to dual boot, treat any OS installation as a potentially destructive disk operation:

- **Back up personal data to an external drive or cloud storage**: Documents, Desktop, Pictures, browser bookmarks/profiles, SSH keys, password manager vaults, and local application data.
- **Save your BitLocker recovery key**: If Windows Device Encryption or BitLocker is enabled, back up the 48-digit recovery key offline before changing partitions or boot order.
- **Export software licenses and product keys** for any paid applications you might later run in a VM or on another machine.
- **Disable Fast Startup and hibernation** if you plan to dual boot or read NTFS drives from Linux: open an Administrator terminal in Windows and run `powercfg /h off`, then perform a full shutdown.

## 4. Choose your migration path

Pick the option that matches your risk tolerance:

1. **Try first with a Live USB (zero changes to Windows)**: [Download AnduinOS](./Download-AnduinOS.md), [burn a USB stick](./Burn-A-USB-Stick.md), and boot from USB to verify hardware and desktop workflow.
2. **Dual boot on two separate disks (safest side-by-side option)**: Keep Windows on its existing drive and install AnduinOS on a dedicated second SSD. Follow [Dual Boot with Windows](./Dual-Boot-With-Windows.md).
3. **Replace Windows completely**: Once your backup is verified and Live USB hardware checks pass, follow [Install AnduinOS from USB](./Install-AnduinOS-From-USB.md) and choose to erase the target disk.

!!! note "Secure Boot and first boot"

    AnduinOS supports UEFI Secure Boot. If Secure Boot is enabled on your PC, review the [Secure Boot Guide](./First-Boot-For-Secure-Boot.md) beforehand so you know what to expect during first boot.

## 5. First steps after installing

After your first login:

1. Connect to the network and [update your system](./Update-Your-System.md).
2. Install your everyday applications from **Software** (Flatpak) or APT — see [Install, remove and choose default applications](./Installing-Applications.md).
3. Copy your backed-up files into your home directory (`~/Documents`, `~/Pictures`, etc.) or [mount a secondary disk](./Mount-Second-Disk.md).
4. Review [Keyboard Shortcuts](./Keyboard-Shortcuts.md) and [Shortcuts, Taskbar and Wallpaper](./Shortcuts-and-Appearance.md) to tune the desktop to your habits.
5. Configure regular snapshots and off-device copies using [Setup Backup](./Backup-And-Restore.md).

For a factual comparison of AnduinOS defaults against Ubuntu, Linux Mint, and Zorin OS, see the [distribution comparison](https://www.anduinos.com/Compare.html). For Android apps, ROCm, Active Directory domains, and alternative desktop environments, see the [compatibility FAQ](./Compatibility-FAQ.md).
