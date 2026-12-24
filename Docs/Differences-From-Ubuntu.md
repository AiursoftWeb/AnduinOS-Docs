# Differences from Ubuntu

AnduinOS 2 builds on Ubuntu's APT package archive and release base, but intentionally departs from stock Ubuntu defaults in its installer, packaging, storage, boot architecture, memory and resource management, kernel tuning, desktop tools, and telemetry.

This page documents those behavioral differences for users and administrators who are already familiar with Ubuntu.

## Quick reference

| Area | Stock Ubuntu desktop default | AnduinOS 2 default | Primary reference |
| --- | --- | --- | --- |
| System identity (`/etc/os-release`) | `ID=ubuntu`, `ID_LIKE=debian` | `ID=anduinos`, `ID_LIKE=debian`, `UBUNTU_CODENAME=<suite>` | [System identity](#1-system-identity-and-third-party-scripts) |
| Installer & partitioning | Flutter/Subiquity installer; guided side-by-side auto-resizes partitions; `ext4` default | Native GTK4 installer (`anduinos-installer-beta`); fixed reviewed installation plan; guided coexistence uses existing unallocated space without auto-shrinking; Btrfs + Zstd presets + `New OS` baselines; explicit opt-in sudo/autologin/SSH switches | [Install AnduinOS from USB](./Install/Install-AnduinOS-From-USB.md) |
| Snap & App Store | `snapd` preinstalled; Snap-first App Center; Firefox via Snap | `snapd` blocked by default (`anduinos-no-snapd`, opt-out supported); GNOME Software + Flatpak/Flathub; native Mozilla Firefox `.deb` (`firefox-anduinos`) | [Installing Applications](./Install/Installing-Applications.md), [Snap opt-out](./Applications/Store/Snap-Store/Snap-Store.md) |
| APT & release upgrades | Ubuntu archives; `do-release-upgrade` across Ubuntu releases | Ubuntu archives + signed `packages.anduinos.com` (`APKG`); scoped `unattended-upgrades`; do not run `do-release-upgrade` independently | [Update Your System](./Install/Update-Your-System.md) |
| Filesystem & recovery | `ext4` root; no built-in snapshot rollback or offline recovery partition | Btrfs (`@root`, separate Home subvolume, `@snapshots`); pre-DPKG snapshots; independent `AOS_RECOVERY` partition on 2.0.6+ fresh installs | [Btrfs Backup and Recovery](./Skills/System-Management/Btrfs-Backup-and-Recovery.md), [Recovery Environment](./Skills/System-Management/Recovery-Environment.md) |
| Boot stack & Secure Boot | Ubuntu-signed GRUB; `initramfs-tools` (or transitional initrd); separate DKMS key handling | Pure Dracut initramfs; AnduinOS-maintained GRUB (`anduinos-grub`, Btrfs + LUKS2 + Argon2) + Ubuntu-signed shim & kernels; one unified local MOK identity; adaptive GRUB menu policy | [Boot Stack and Signing Architecture](./Install/Secure-Boot-Signing-Architecture.md), [GRUB Boot Menu](./Skills/System-Management/GRUB-Boot-Menu.md) |
| Swap & memory protection | Disk swapfile/partition (`vm.swappiness=60`); `systemd-oomd` without `uresourced` | Zram-first layered swap (50% RAM, LZ4, priority 100, `vm.swappiness=100`, `vm.page-cluster=0`) + disk swap; `uresourced` + scoped `systemd-oomd` with GUI controls | [Swap Control Strategy](./Skills/System-Management/Swap-Control-Strategy.md), [Desktop Resource Protection](./Skills/System-Management/Desktop-Resource-Protection.md) |
| Kernel & sysctl defaults | Default Ubuntu preemption & sysctl; `apparmor_restrict_unprivileged_userns=1` | `preempt=full`; `apparmor_restrict_unprivileged_userns=0` (AppImage/Electron compatibility); TCP BBR + `fq` + TFO; lower dirty-writeback ratios; 524,288 inotify limits | [Kernel parameters and sysctl defaults](#8-kernel-parameters-and-sysctl-defaults) |
| Desktop & admin tools | GNOME with Yaru theme and Ubuntu Dock | GNOME Wayland session with a clean, efficient layout + first-party Welcome Center, Control Panel, Driver Center, Disk Snapshots Manager, and Virtual Memory Control | [Control Panel](./Applications/System/Control-Panel/Control-Panel.md) |
| Telemetry & MOTD | `50-motd-news` contacts `motd.ubuntu.com`; Ubuntu Pro notices | `50-motd-news` replaced with a no-op stub; no Canonical telemetry defaults or Ubuntu Pro prompts | [Telemetry, MOTD, and open-source transparency](#10-telemetry-motd-and-open-source-transparency) |

## What stays the same as Ubuntu

Before looking at differences, it helps to be clear about the compatibility boundary:

- **Shared Ubuntu APT archives and `.deb` compatibility**: AnduinOS tracks Ubuntu release suites (such as Ubuntu 26.04 LTS `resolute` for AnduinOS 2.0 LTS) and uses standard `apt` and `dpkg` package management. Most Ubuntu CLI utilities, libraries, developer toolchains, and documentation apply directly.
- **Ubuntu generic/HWE kernels and firmware ecosystem**: AnduinOS ships Ubuntu's officially signed kernels and hardware support stack rather than a custom-patched kernel fork.
- **Standard Linux desktop foundations**: `systemd`, `NetworkManager`, `PipeWire`, `Wayland`, `Flatpak`, `UFW`, and standard GNOME settings schemas work as expected.

## 1. System identity and third-party scripts

AnduinOS provides its own `base-files` package derived from Ubuntu's `base-files`. On an AnduinOS 2 installation, `/etc/os-release` identifies the operating system as AnduinOS while keeping the upstream Ubuntu suite codename:

```ini
ID=anduinos
ID_LIKE=debian
VERSION_CODENAME=resolute
UBUNTU_CODENAME=resolute
```

The exact `VERSION_CODENAME` and `UBUNTU_CODENAME` values match your installed AnduinOS release branch (for example `resolute` on 2.0 LTS or `stonking` on 2.1).

**What this means in practice**:

- Third-party vendor installation scripts (such as Docker, Kubernetes, or language repositories) that check `ID=ubuntu` will see `ID=anduinos` and `ID_LIKE=debian`.
- When adding an Ubuntu-targeted third-party APT repository manually, use `UBUNTU_CODENAME` (rather than assuming `ID=ubuntu`) and verify the repository supports your architecture and release suite.

## 2. Installer behavior and partitioning safeguards

Instead of Ubuntu's Flutter/Subiquity desktop installer (or legacy Ubiquity), AnduinOS 2 ships its own native GTK4 installer (`anduinos-installer-beta`) with several deliberate behavioral differences:

- **Fixed, reviewable installation plan**: Before any destructive disk work starts, the installer shows a complete **Review** summary covering target disk, filesystem, Btrfs subvolumes, partition layout, account policy, optional software, Secure Boot state, and bootloader target. Once you confirm, the executor runs that reviewed plan strictly as a fixed specification rather than reinterpreting form state mid-install.
- **Guided coexistence never auto-shrinks another OS**: Unlike Ubuntu's guided "Install alongside" slider that resizes existing NTFS partitions automatically, AnduinOS's guided coexistence path installs only into **existing unallocated space** (and an existing EFI System Partition on UEFI) and refuses to guess when no safe candidate exists. In the bounded manual GPT editor, explicit shrinking of plain NTFS or offline ext4 partitions runs strict read-only safety checks and fails closed on BitLocker, hibernation/Fast Startup, mounted volumes, or unclean filesystems.
- **Btrfs-first with compression presets and `New OS` factory baselines**: Automatic and guided modes default to **Btrfs** with selectable compression presets (none, fast `Zstd 1`, balanced `Zstd 3` default, or save space `Zstd 6`), separating system, personal files, logs, snapshots, containers, and virtual-machine images into dedicated subvolumes and creating protected **New OS** System and Home recovery baselines at install completion for [Factory Reset](./Applications/System/Disk-Snapshots-Manager/Disk-Snapshots-Manager.md#factory-reset). Selecting **Ext4 (classic)** automatically removes the Btrfs snapshot manager so no non-functional rollback UI remains installed. The manual editor also offers **XFS** and **F2FS** for single-root layouts.
- **Proactive UEFI Secure Boot guidance**: On UEFI machines where Secure Boot is currently disabled, the installer presents an upfront recommendation screen with a direct **Restart to UEFI Firmware Settings** button (or **Skip**) before touching disks. When Secure Boot is enabled, it provisions the machine-local MOK identity and queues first-boot enrollment automatically.
- **Offline-capable, fastest mirror, language IMEs, and Wi-Fi migration**: The base OS installs fully offline. When online, the installer automatically probes for a fast Ubuntu APT mirror, optionally applies updates, detects hardware drivers, installs extended multimedia codecs (`anduinos-multimedia-codecs`), pulls language-specific input methods (such as AnduinOS Rime for Simplified Chinese), and migrates Live-session Wi-Fi profiles to the installed system.
- **Explicit opt-in advanced access switches**: The installer offers three independent switches (all off by default, while still requiring a non-blank user password): passwordless `sudo`, automatic desktop login, and SSH password login (OpenSSH server is included so GNOME Settings can toggle it later, remains disabled unless switched on, and never enables root password login).

See [Install AnduinOS from USB](./Install/Install-AnduinOS-From-USB.md) and [Dual Boot with Windows](./Install/Dual-Boot-With-Windows.md) for the full installation workflow.

## 3. Applications, Snap blocking, Flatpak, and Firefox

### Snap is blocked by default (with explicit opt-out)

Stock Ubuntu preinstalls `snapd` and routes several core desktop packages (including Firefox and the App Center) through Snap.

AnduinOS installs `anduinos-no-snapd`, which owns `/etc/apt/preferences.d/no-snap.pref` (a negative APT pin) and declares `Conflicts: snapd`. As a result:

- Running `sudo apt install snapd` normally reports no installation candidate.
- Ubuntu transitional packages that depend on `snapd` will not silently pull Snap back onto the system.
- If a specific workflow requires Snap, you can explicitly opt out without removing the desktop by following [Snap: default blocking and explicit opt-out](./Applications/Store/Snap-Store/Snap-Store.md).

### Native Firefox `.deb` instead of Snap

Instead of Ubuntu's transitional Snap `firefox` package, AnduinOS ships `firefox-anduinos`, which repackages Mozilla's official upstream `.deb` from `https://packages.mozilla.org/apt` and declares `Conflicts: firefox` / `Replaces: firefox`. Firefox updates through standard APT without requiring `snapd`.

### GNOME Software + Flatpak / Flathub

The built-in **Software** application (`anduinos-appstore`) is upstream GNOME Software configured with Flatpak and [Flathub](./Applications/Store/Flathub/Flathub.md) rather than Ubuntu's Snap-first App Center. System updates applied through Software use **Offline Updates** (`Restart & Update`), installing package upgrades outside the active desktop session.

See [Install, remove and choose default applications](./Install/Installing-Applications.md) and [Update your system](./Install/Update-Your-System.md) for the full software workflow.

## 4. APT repositories, automatic updates, and release upgrades

### Signed AnduinOS APT repository

Alongside standard Ubuntu mirrors, AnduinOS configures its own signed APT repository (`packages.anduinos.com`, `Origin: Aiursoft Apkg`, `-addon` and `-webapps` channels) containing the modular `.deb` packages that supply the desktop, system tools, boot integration, and branding.

### Scoped `unattended-upgrades` policy

AnduinOS configures `unattended-upgrades` through `anduinos-apt-config` (`anduinos-apt-config-for-china` on the China mirror, or `anduinos-apt-config-dev` on testing channels) in `/etc/apt/apt.conf.d/52anduinos-unattended-upgrades` with an explicit source policy matching the default OS repositories:

- **Allowed automatically**: Ubuntu base, `-security`, `-updates`, and `-backports` archives for the current release (Ubuntu `-backports` keeps APT's `NotAutomatic: yes` / `ButAutomaticUpgrades: yes` pinning, so it only updates packages explicitly opted into from backports), plus the current release's AnduinOS `-addon` and `-webapps` channels.
- **Not added to the automatic policy**: Ubuntu `-proposed` and unrelated third-party repositories.

Manual `sudo apt update && sudo apt upgrade` commands and GNOME Software updates still consider all enabled repositories according to standard APT rules. See [Update your system](./Install/Update-Your-System.md).

### Do not run `do-release-upgrade` across Ubuntu releases

!!! warning "Wait for an AnduinOS-supported release upgrade path"

    Do not run Ubuntu's `do-release-upgrade` tool or manually edit APT suite names to jump an existing AnduinOS installation to a newer Ubuntu release (such as Ubuntu 26.10).

    Ubuntu's 26.10 signed GRUB no longer reads Btrfs `/boot`, whereas AnduinOS keeps `/boot` inside the Btrfs root filesystem so kernels stay paired with snapshots. Replacing AnduinOS's boot stack or jumping suites independently can make the system unbootable. See [Boot Stack and Signing Architecture](./Install/Secure-Boot-Signing-Architecture.md) for details.

## 5. Storage, Btrfs snapshots, and Independent Recovery

Stock Ubuntu desktops default to an `ext4` root filesystem without integrated pre-upgrade snapshots or an independent graphical recovery partition.

### Default Btrfs layout and built-in snapshot management

Supported fresh AnduinOS installations default to **Btrfs** with dedicated subvolumes (`@root`, separate Home subvolume, and `@snapshots`) and keep `/boot` inside the Btrfs root filesystem.

Built-in [Disk Snapshots Manager](./Applications/System/Disk-Snapshots-Manager/Disk-Snapshots-Manager.md) provides:

- **Separate System and Personal Files histories**: Rolling back the operating system preserves your Home files; rolling back Personal Files preserves the current OS root.
- **Automatic pre-DPKG snapshots**: System snapshots are created before real package transactions, alongside optional scheduled snapshots (with a default **40 GiB** minimum free-space guard).
- **Per-file version recovery**: Right-clicking a local file in Files provides **View File History…** to recover an earlier copy without rebooting or rolling back all of Home.
- **Scheduled Btrfs integrity checks**: Automatic Btrfs scrubs run periodically on the root filesystem (30-day cycle, 50 MiB/s per-device limit, deferred on battery by default) and report health in **Information → Disk Health**.

See [Btrfs snapshots: a practical backup and recovery walkthrough](./Skills/System-Management/Btrfs-Backup-and-Recovery.md).

### Independent Recovery Environment (fresh 2.0.6+ installs)

Fresh AMD64 and ARM64 installations created with **Erase disk** on a supported unencrypted single-device Btrfs layout reserve an unmounted **256 MiB** ext4 partition labelled **`AOS_RECOVERY`**.

If the installed system cannot boot—even when the installed kernel, initramfs, or startup services are damaged—you can select **AnduinOS Recovery Environment** in GRUB to boot an independent Linux kernel, BusyBox, Rust offline recovery engine, and C/LVGL graphical snapshot browser to restore a working Btrfs snapshot without a Live USB or network connection.

See [Recovery Environment: Design and Maintenance](./Skills/System-Management/Recovery-Environment.md).

## 6. Boot stack, Dracut, GRUB policy, and Secure Boot

### Pure Dracut initramfs

AnduinOS 2 uses a pure **Dracut** initramfs stack (`anduinos-boot-tools`) rather than `initramfs-tools`. Administrators accustomed to editing `/etc/initramfs-tools/` and running `update-initramfs` should use Dracut configuration drop-ins and `dracut` / AnduinOS boot-tools workflows instead.

### AnduinOS-maintained GRUB with unified machine-local MOK signing

Starting with fresh 2.0.5 AMD64 and ARM64 installations, AnduinOS replaces Ubuntu's GRUB binary with an AnduinOS-maintained GRUB (`anduinos-grub`, `anduinos-shim-signed`, and `anduinos-secureboot-toolkit`) while **keeping Ubuntu's officially signed shim and kernels**:

- **Why**: Maintaining `anduinos-grub` preserves Btrfs, LUKS2, and Argon2 support inside GRUB so `/boot` can stay inside the Btrfs root filesystem alongside snapshots.
- **How Secure Boot works**: The installer generates one unique **machine-local unified signing key pair** on each installed computer (no shared private key is ever shipped in the ISO). That single MOK identity signs both the deployed GRUB EFI binary (via `sbsign`, validated by shim) and locally compiled DKMS modules (via `sign-file`, validated by the kernel).
- **First boot**: On Secure Boot systems, you confirm one guided MOK enrollment screen on the first restart after installation.

See [The AnduinOS Boot Stack and Secure Boot Signing](./Install/Secure-Boot-Signing-Architecture.md) and the [Secure Boot Guide](./Install/First-Boot-For-Secure-Boot.md).

### Adaptive GRUB menu wait policy

GRUB boot selection and wait timing are managed through **Control Panel → Startup and Boot** (`/etc/default/grub.d/99-anduinos-control-panel.cfg`) rather than ad-hoc edits to `/etc/default/grub`:

- **Automatic** (default) adapts to storage and OS count: **3 seconds hidden** on single-OS ext4 (where GRUB environment writes work), **3 seconds visible** on single-OS Btrfs/LUKS/LVM (so recovery and kernels stay reachable without relying on GRUB `grubenv` writes), and **10 seconds visible** when multiple operating systems are detected.
- Selecting an explicit **`0 seconds`** normal wait time works even on dual-boot machines without zeroing `GRUB_RECORDFAIL_TIMEOUT` (which remains 30 seconds for interrupted-boot recovery when supported).

See [GRUB boot menu: default operating system and display](./Skills/System-Management/GRUB-Boot-Menu.md).

## 7. Memory, Swap, and Desktop Resource Protection

### Zram-first layered Swap

Stock Ubuntu desktop installations typically rely on a disk swapfile or swap partition with `vm.swappiness = 60` and do not configure Zram by default.

AnduinOS configures a **Zram-first, layered-priority** Swap architecture (`anduinos-swap-config`) alongside a dedicated disk-swap partition created during installation:

- **Zram defaults**: **50% of total RAM**, **LZ4** compression, swap priority **100**, enabled at boot (`/etc/default/anduinos-zram`).
- **Kernel VM defaults**: `vm.swappiness = 100` (favoring compressed RAM swap over discarding hot UI/application file cache) and `vm.page-cluster = 0` (disabling sequential swap readahead for random-access RAM).
- **Optional Zswap**: Supported (disabled by default) and configurable through [Virtual Memory Control](./Applications/System/Virtual-Memory-Control/Virtual-Memory-Control.md).

See [Swap Control Strategy](./Skills/System-Management/Swap-Control-Strategy.md).

### `uresourced` and scoped `systemd-oomd`

Ubuntu desktop ships `systemd-oomd` for severe memory pressure, but does not package or enable `uresourced` by default.

AnduinOS enables **`anduinos-uresourced`** by default (`/etc/uresourced.conf`), reserving cgroup v2 `MemoryMin` (**250 MiB** by default, within a shared 10% physical RAM budget across active users) and prioritizing CPU/I/O for the active desktop session and foreground application. At the same time, AnduinOS scopes `systemd-oomd` to monitor application and background groups at **80% memory PSI for 20 seconds** while keeping the desktop session itself outside those two monitored groups, with GUI controls under **Virtual Memory Control → Memory Protection**.

See [Desktop Resource Protection](./Skills/System-Management/Desktop-Resource-Protection.md).

## 8. Kernel parameters and sysctl defaults

### Interactive kernel parameters (`anduinos-kernel-parameters`)

`/etc/default/grub.d/99-anduinos-desktop.cfg` appends:

- `preempt=full` — enables full dynamic preemption on the Ubuntu generic/HWE kernel for lower interactive desktop latency without requiring a separate `lowlatency-kernel` package.
- `plymouth.ignore-serial-consoles` — preserves the graphical boot splash when firmware also exposes a serial console (kernel consoles and serial gettys remain unaffected).

For inspecting or customizing boot-time GRUB parameters, see [Update Kernel Parameters](./Skills/System-Management/Update-Kernel-Parameters.md).

### Desktop sysctl defaults (`anduinos-system-tweaks`)

`/etc/sysctl.d/60-anduinos-tweaks.conf` applies several notable departures from stock Ubuntu defaults:

| Setting | AnduinOS value | Practical effect compared to Ubuntu |
| --- | --- | --- |
| `kernel.apparmor_restrict_unprivileged_userns` | `0` | Relaxes Ubuntu 24.04+'s restriction on unprivileged user namespaces so AppImages and Electron sandboxes work without per-application AppArmor workarounds. |
| `net.core.default_qdisc` / `net.ipv4.tcp_congestion_control` / `net.ipv4.tcp_fastopen` | `fq` / `bbr` / `3` | Enables TCP BBR congestion control, Fair Queueing, TCP Fast Open, and 2.5 MB socket buffers (`rmem_max` / `wmem_max`) by default. |
| `vm.dirty_background_ratio` / `vm.dirty_ratio` / `vm.vfs_cache_pressure` | `5` / `10` / `50` | Flushes dirty pages earlier to prevent UI freezes during heavy background disk writes and retains directory/inode caches longer. |
| `fs.inotify.max_user_instances` / `max_user_watches` / `max_queued_events` | `524288` | Prevents file-watcher exhaustion in IDEs, build watchers, and file-sync clients. |

*(Note: `vm.swappiness` in `60-anduinos-tweaks.conf` is superseded by higher-numbered Swap Control `sysctl.d` files when Zram is active. See [System Tweaks and Sysctl](./Skills/System-Management/System-Tweaks-and-Sysctl.md) for the full `sysctl.d` priority hierarchy, server profile comparison, and safe `95-` override instructions.)*

## 9. Desktop session, layout, and first-party tools

- **Wayland-only GNOME session**: AnduinOS runs a GNOME Wayland session (with XWayland for legacy X11 applications) and does not ship an Xorg desktop session.
- **Clean, efficient layout**: Instead of Ubuntu's Yaru + side-dock layout, AnduinOS configures GNOME with a clean single-panel layout and curated GNOME extensions. Installing another desktop environment is not officially supported as an integrated replacement; see the [compatibility FAQ](./Install/Compatibility-FAQ.md).
- **First-party administration tools**: Rather than scattering system tasks across command-line tools or Ubuntu-specific dialogs, AnduinOS provides integrated desktop utilities:
  - [Welcome Center](./Applications/System/Welcome-Center/Welcome-Center.md) — initial setup, updates, and quick toggles (including UFW firewall).
  - [Control Panel](./Applications/System/Control-Panel/Control-Panel.md) — centralized system, APT mirror/update, boot menu, firewall, and backup settings.
  - [Driver Center](./Applications/System/Driver-Center/Driver-Center.md) — hardware drivers, firmware/MOK Secure Boot trust inspection, and repair.
  - [Disk Snapshots Manager](./Applications/System/Disk-Snapshots-Manager/Disk-Snapshots-Manager.md) and [Virtual Memory Control](./Applications/System/Virtual-Memory-Control/Virtual-Memory-Control.md) — graphical Btrfs snapshot, Zram/Swap, and `uresourced` controls.
  - [AnduinOS Appearance](./Applications/System/AnduinOS-Appearance/AnduinOS-Appearance.md), [YubiKey Security Center](./Applications/System/YubiKey-Security-Center/YubiKey-Security-Center.md), and terminal [Bash Command Suggestions](./Applications/System/Bash-Command-Suggestions/Bash-Command-Suggestions.md).

## 10. Telemetry, MOTD, and open-source transparency

- **No MOTD phone-home or Ubuntu Pro ads**: AnduinOS's `base-files` replaces `/etc/update-motd.d/50-motd-news` with an `exit 0` no-op stub so terminal and SSH logins never contact `motd.ubuntu.com` or fetch remote promotional text. Canonical telemetry defaults and Ubuntu Pro promotional notices are not shipped.
- **End-to-end open-source build chain**: All modular OS packages ([AnduinOS-Packages](https://github.com/AiursoftWeb/AnduinOS-Packages)), the declarative ISO builder ([AnduinOS-2](https://github.com/AiursoftWeb/AnduinOS-2)), and the [APKG](https://github.com/AiursoftWeb/Apkg) packaging toolchain ([APKG guide](./Apkg/Introduction.md)) are publicly open-source.

---

For a broader, side-by-side comparison of AnduinOS defaults against Ubuntu, Linux Mint, and Zorin OS, see the [distribution comparison](https://www.anduinos.com/Compare.html).
