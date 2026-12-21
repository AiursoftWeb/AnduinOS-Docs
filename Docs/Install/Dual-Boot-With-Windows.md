# Dual Boot AnduinOS with Windows

Back up all important data and your BitLocker recovery key before changing
partitions or EFI boot settings. Although AnduinOS supports installation
alongside Windows, using a separate physical disk for AnduinOS is strongly
recommended. It is the safest and simplest configuration.

A same-disk installation requires more care. BitLocker and TPM measurements,
Windows Fast Startup and hibernation, Secure Boot, Windows maintenance, and
changes to EFI boot entries or boot order can all affect a dual-boot system.
Windows and AnduinOS must also share one partition table, so a partitioning
mistake can affect both systems.

## 5-Point Pre-Flight Checklist

Complete these five checks **in Windows** before booting the AnduinOS USB installer:

- [ ] **Back up personal files & BitLocker recovery key** (sign in to your Microsoft account or save the 48-digit key offline).
- [ ] **Disable Windows Fast Startup & hibernation** via Administrator terminal: `powercfg /h off`.
- [ ] **Suspend BitLocker protection** before shrinking partitions or changing EFI boot entries.
- [ ] **Leave at least 50 GiB of unallocated space** (25 GiB minimum) via Windows Disk Management if sharing one physical disk — or use a dedicated second SSD.
- [ ] **Verify UEFI mode & Secure Boot**: read the [Secure Boot Guide](./First-Boot-For-Secure-Boot.md) so you know what to expect on first boot (MOK enrollment).

!!! tip "Secure Boot Support"

    AnduinOS supports Secure Boot alongside Windows. Read the
    [Secure Boot Guide](./First-Boot-For-Secure-Boot.md) before installation
    so that you understand the MOK enrollment process.

## Two physical disks (strongly recommended)

Use one physical disk for Windows and a different physical disk for AnduinOS.
This keeps their operating-system and data partitions independent. AnduinOS
can create its own EFI System Partition on its target disk instead of placing
both systems' boot files in the same partition.

1. Back up your data and BitLocker recovery key.
2. Install Windows on the first disk. Leave the intended AnduinOS disk unused.
3. Fully shut down Windows. Do not restart from a hibernated or Fast Startup
   state.
4. Boot the AnduinOS installation media in UEFI mode.
5. Select only the dedicated AnduinOS disk and choose **Erase Disk**. Carefully
   verify its model, capacity, and device name before confirming—the selected
   disk will be erased.
6. After installation, select Windows or AnduinOS from GRUB or the firmware's
   boot menu.

Even with separate disks, firmware boot order and TPM measurements are
machine-wide. Windows may therefore request the BitLocker recovery key after
some firmware or bootloader changes. Keep that key available.

!!! warning "Install Windows first"

    Installing Windows after AnduinOS can change EFI boot entries or make
    Windows Boot Manager the first boot option. Installing Windows first
    avoids that additional recovery work.

## One physical disk

When the AnduinOS installer detects Windows on a UEFI/GPT disk, it adds a dedicated **Install alongside Windows** option on the storage strategy screen (disks without Windows keep the standard three options).

### Option A: Use existing unallocated space (safest on one disk)

If you already freed unallocated space in Windows Disk Management (**25 GiB minimum**, **50 GiB or more recommended**), **Install alongside Windows** detects that space automatically and installs AnduinOS without touching any Windows partition.

1. Back up all important data and the BitLocker recovery key.
2. Disable Windows Fast Startup and hibernation from an Administrator terminal:

```powershell title="Windows Administrator terminal"
powercfg /h off
```

3. Suspend BitLocker protection before resizing partitions or changing boot entries.
4. Open **Disk Management** in Windows, right-click `C:`, choose **Shrink Volume**, and leave the reclaimed space **Unallocated** (do not format it).
5. Fully shut down Windows (`shutdown /s /t 0`), boot the AnduinOS USB in UEFI mode, select the Windows disk, and choose **Install alongside Windows**.
6. Verify the live partition bar shows your Windows partitions untouched and AnduinOS placed in the unallocated space, then click **Next**.

### Option B: Guided NTFS shrink inside the installer

If no large unallocated space exists yet, **Install alongside Windows** runs a read-only safety check (`ntfsresize --info`) on the primary Windows NTFS volume (automatically skipping the small WinRE recovery partition):

- **Strict safety gates:** If BitLocker / Device Encryption is active, Windows is hibernated or Fast Startup is enabled, the NTFS volume is unclean (needs `chkdsk`), or shrinking would require unsafe MFT metadata relocation, the installer **refuses to shrink** and displays step-by-step repair instructions. There is no force-continue bypass.
- **Single-slider split:** When every check passes, the installer shows a single slider with a live `Windows · AnduinOS` readout and proportional disk preview bar. You must explicitly confirm that your files are backed up before **Next** becomes enabled.
- **Need full control?** Click **Open Advanced Partitioning** at any time to switch to the manual partition editor (which also supports resizing plain NTFS/ext4 volumes and inspecting exact MiB offsets).

## How It Works Under the Hood (For Power Users)

**Install alongside Windows** is a thin guided frontend that generates a standard `ManualStorageSelection` and passes through the exact same validation, write-set, ESP conflict check, and executor pipeline as Advanced Partitioning:

- **Partition layering & ESP reuse:**
  - Reuses the existing healthy Windows EFI System Partition without formatting it. AnduinOS installs its signed shim and GRUB under `/boot/efi/EFI/AnduinOS/` while leaving `/boot/efi/EFI/Microsoft/Boot/bootmgfw.efi` untouched.
  - Preserves the Microsoft Reserved Partition (MSR) and Windows Recovery Environment (WinRE) untouched.
  - Carves an automatic Swap partition (according to RAM/disk policy) and a Btrfs root partition (`@root` and `@home` subvolumes) inside the unallocated or newly reclaimed space.
- **Files & firmware entries written:**
  - `/etc/fstab` mounts the reused ESP at `/boot/efi` and the new Btrfs subvolumes at `/` and `/home`.
  - `/etc/adjtime` is set to `LOCAL` when Windows Boot Manager is detected, keeping clocks aligned across both OSes.
  - Registers an `AnduinOS` UEFI NVRAM boot entry pointing to `\EFI\AnduinOS\shimx64.efi` (or `shimaa64.efi` on ARM64) and generates a direct UEFI `BootNext` Windows handoff entry in GRUB so booting Windows does not chainload through GRUB or disturb BitLocker TPM measurements.
- **Recovery & removal:**
  - You can always boot Windows directly from your motherboard's UEFI boot menu (`F12` / `F8` / `Esc`) at any time.
  - To remove AnduinOS later, boot into Windows, delete only the Linux Swap and Btrfs partitions in Disk Management, remove `/EFI/AnduinOS` from the ESP if desired, and set `Windows Boot Manager` first in UEFI firmware settings.

## Hardware Clock (RTC)

Windows stores local time in the motherboard hardware clock (RTC) by default, whereas Linux normally uses UTC. When a fresh UEFI installation detects a Windows Boot Manager on the same disk or a separate disk, the AnduinOS installer automatically configures `/etc/adjtime` to `LOCAL` so the clock stays accurate when switching between Windows and AnduinOS.

Single-OS installations without Windows keep the standard UTC hardware clock. If you have configured Windows to use UTC via the `RealTimeIsUniversal` registry setting, switch AnduinOS back to UTC after installation with:

```bash
sudo timedatectl set-local-rtc 0
```
