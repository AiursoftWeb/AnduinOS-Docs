# Rescue Center

**AnduinOS Rescue Center** (`anduinos-rescue-center`) is the built-in graphical offline recovery tool included in the AnduinOS Live environment. When an installed AnduinOS system fails to boot, needs an earlier Btrfs snapshot restored, has a forgotten local account password, or requires copying personal files out before reinstalling, boot from an AnduinOS Live USB and open **Rescue Center** from the desktop shortcut or application launcher.

![AnduinOS Rescue Center Home Workspace](rescue-center-home.png)

!!! note
    Rescue Center is designed for the AnduinOS Live session. If you launch it on a normally booted installation, it warns you and permanently prevents modifying the currently running root filesystem.

## Selecting an Offline Installation

When launched, Rescue Center inspects disks **read-only** (with journal replay disabled where supported) and presents detected AnduinOS installations as clickable cards:

- **Detected AnduinOS installations:** Positively identified via `/etc/os-release`, showing the hostname, disk model, filesystem, partition path, and size.
- **Encrypted volumes (LUKS2):** Locked LUKS2 containers appear without claiming an OS identity. Select one to unlock it with your disk passphrase or emergency recovery key (passwords are passed over stdin, never command-line arguments). Any mapping opened by Rescue Center is closed cleanly when you switch systems or exit.
- **Advanced selection:** Lists all detected disks and partitions so you can manually inspect systems not matched automatically. Running systems, the Live installation medium, and Windows partitions remain protected and non-selectable.

Before any mutating repair runs, Rescue Center re-verifies the target's stable block-device and filesystem identity.

## Recovery Workspace Tools

Once an offline installation is selected, the pinned top sidebar card displays the locked target (hostname, monospace partition path, and a **Choose another system** button), and the grouped sidebar organizes tools by recovery priority:

### System Recovery

- **Snapshots & restore** *(standard AnduinOS Btrfs layout)*: Lists system deployments (`@root`) with their source (`Before update`, `Automatic`, `Factory`, `Manual`) and health pills (`Ready`, `Broken`, `Incomplete`). You can create a new offline recovery point or roll back `@root` immediately while leaving personal files in `@home` untouched. A pre-restore safety snapshot is enabled by default, and interrupted restores resume atomically.
- **Boot repair**: Runs static, read-only diagnostics on kernel/initrd pairs, `/boot/grub/grub.cfg`, the signed AnduinOS EFI loader, and the active UEFI firmware boot entry. The **Boot Status Spotlight** highlights findings above the fold and offers **Rebuild AnduinOS boot** when a valid FAT EFI System Partition is confirmed on the selected disk. Guided repair follows the installer's vendor-only GRUB policy (never modifying other EFI vendors or `EFI/BOOT`) and streams live command output while keeping the window protected during writes. On installer-created encrypted systems, diagnosis also validates that the internal machine key unlocks the LUKS container before enabling repair.
  - **Secure Boot MOK trust recovery** *(UEFI Secure Boot + AnduinOS GRUB)*: When Secure Boot is enabled on a system whose firmware MOK list does not trust the target installation's existing certificate (for example after a motherboard swap, BIOS reset, skipped MokManager confirmation, or enabling Secure Boot after installation), **Boot repair** reports `Secure Boot trust: Not enrolled` and offers **Enroll boot certificate**. After verifying with `sbverify` that the target's public `.der` certificate matches the installed `EFI/AnduinOS/grub*.efi`, Rescue Center queues that public certificate into UEFI NVRAM (`mokutil --import`, password `123456`, `--timeout -1`) without reading private keys or writing to the target disk; if the `AnduinOS` UEFI firmware boot entry was also cleared while `EFI/AnduinOS/shim*.efi` is still intact, it recreates that NVRAM boot entry so even dual-boot machines launch MokManager on the next reboot. Shut down Live, remove the USB drive, and confirm **Enroll MOK** (`123456`) on the blue MokManager screen at next boot (if `EFI/AnduinOS/` itself was deleted, restart into the Live media to complete MokManager first, then run **Rebuild AnduinOS boot**). If the ESP `EFI/AnduinOS/grub*.efi` binary has an invalid or mismatched signature (`Signature mismatch`) while the system's unified MOK certificate is already trusted by firmware, **Enroll boot certificate** stays disabled and **Rebuild AnduinOS boot** remains available to re-sign and restore the bootloader from the verified installed package.

![AnduinOS Rescue Center Boot Repair Spotlight](rescue-center-boot.png)

### Files & Access

- **File browser**: Explores the offline filesystem read-only through a descriptor-confined helper that never follows symlinks or special files onto the Live host. Copy individual files or folders safely out to your Home directory or removable media without overwriting existing destinations.
- **Password reset**: Resets a local account's login password on the offline installation. *(Note: resetting a login password does not unlock an existing encrypted GNOME login keyring.)*

### Advanced

- **Emergency terminal** *(Live session only)*: Opens a dedicated Ptyxis root shell chrooted into the selected offline installation (mounting `@home` at `/home` on standard Btrfs layouts). Closing the terminal triggers a visible cleanup wait that verifies all temporary chroot mounts are cleanly released before Rescue Center exits or installation starts.
- **System details**: Displays read-only OS release metadata, version, hostname, filesystem, partition path, installed kernels, and Btrfs snapshot compatibility.

## Advanced Administration & System Files

Rescue Center keeps its GTK4/Libadwaita UI completely unprivileged and delegates all disk probing and offline mutations to fixed Polkit helpers.

### Installed Packages & Files

| Path | Role |
|---|---|
| `/usr/bin/anduinos-rescue-center` | Unprivileged GTK4/Libadwaita graphical frontend (`com.anduinos.RescueCenter`) |
| `/usr/libexec/anduinos-rescue-center-helper` | Privileged helper requiring administrator authentication (`auth_admin_keep`) on normal systems |
| `/usr/libexec/anduinos-rescue-center-live-helper` | Live-session entry point verifying `/run/anduinos-live/environment` before delegating to the narrow dispatcher |
| `/usr/share/polkit-1/actions/com.anduinos.RescueCenter.policy` | Polkit policy strictly authorizing only the two fixed helper executables |
| `/etc/xdg/autostart/anduinos-rescue-center-live-shortcut.desktop` | Creates the trusted desktop shortcut automatically during Live sessions (`/usr/lib/anduinos-rescue-center/create-live-shortcut`) |
| `/usr/lib/python3/dist-packages/anduinos_rescue_center/` | Python UI and storage/boot/snapshot/file recovery modules |

### Manual Verification & CLI Workflows

- **Inspect disks and EFI boot entries manually from a Live terminal:**
  ```bash
  lsblk -f
  sudo efibootmgr -v
  ```
- **Verify Rescue Center package integrity or launch from a terminal to view GTK diagnostics:**
  ```bash
  dpkg -L anduinos-rescue-center
  anduinos-rescue-center
  ```
- **FAT / exFAT USB copy tip:** Because file export stages files with Unix ownership and private directory permissions, export to your Live Home folder first when saving onto FAT32/exFAT drives, then copy the exported files onto the USB drive using Files.
