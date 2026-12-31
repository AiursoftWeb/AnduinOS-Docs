# Differences from Ubuntu

AnduinOS 2 builds on Ubuntu's APT package archive, kernels, and release base, but intentionally departs from stock Ubuntu defaults in its installer, packaging, storage, boot architecture, memory and resource management, kernel/I/O/Wi-Fi tuning, gaming and Windows-migration workflow, desktop defaults, and telemetry.

This page documents those concrete behavioral differences—and the exact packages and files that own them—for users and administrators already familiar with Ubuntu.

## Quick reference

| Area | Stock Ubuntu desktop default | AnduinOS 2 default | Primary reference |
| --- | --- | --- | --- |
| System identity (`/etc/os-release`) & upstream override footprint | `ID=ubuntu`, `ID_LIKE=debian` | `ID=anduinos`, `ID_LIKE=debian`, `UBUNTU_CODENAME=<suite>`; across ~96 modular `.aosproj` packages, **`base-files` is the only package overriding an upstream Ubuntu package by the same name** | [System identity](#1-system-identity-and-minimal-upstream-override-footprint) |
| Installer & partitioning | Flutter/Subiquity installer; `ext4` default | Native GTK4 installer (`anduinos-installer-beta`); fixed reviewed plan; **Install alongside Windows** uses existing unallocated space or runs read-only `ntfsresize` safety gates before unlocking a single-slider guided NTFS split; Btrfs + Zstd + `New OS` baselines; SSD/NVMe LUKS2 workqueue tuning (Pro); explicit opt-in sudo/autologin/SSH switches | [Install AnduinOS from USB](./Install/Install-AnduinOS-From-USB.md), [Dual Boot with Windows](./Install/Dual-Boot-With-Windows.md) |
| Snap & App Store | `snapd` preinstalled; Snap-first App Center; Firefox via Snap | `snapd` blocked by default (`anduinos-no-snapd`, opt-out supported); GNOME Software + Flatpak/Flathub; native Mozilla Firefox `.deb` (`firefox-anduinos`) | [Installing Applications](./Install/Installing-Applications.md), [Snap opt-out](./Applications/Store/Snap-Store/Snap-Store.md) |
| APT & release upgrades | Ubuntu archives; `do-release-upgrade` across Ubuntu releases | Ubuntu archives + signed `packages.anduinos.com` (`APKG`); `unattended-upgrades` mirrored to default Ubuntu + AnduinOS channels (`-security`, `-updates`, `-backports`, `-addon`, `-webapps`); do not run `do-release-upgrade` independently | [Update Your System](./Install/Update-Your-System.md) |
| Filesystem, Btrfs NoCOW & recovery | `ext4` root; no built-in snapshot rollback or offline recovery partition | Btrfs (`@root`, separate Home subvolume, `@snapshots`); pre-DPKG snapshots & 40 GiB space guard; automatic Btrfs NoCOW (`+C`) on VM/database dirs; Live USB [Rescue Center](./Applications/System/Rescue-Center/Rescue-Center.md); independent `AOS_RECOVERY` partition on supported fresh **AnduinOS 2 Pro** installs | [Btrfs Backup and Recovery](./Skills/System-Management/Btrfs-Backup-and-Recovery.md), [Recovery Environment](./Skills/System-Management/Recovery-Environment.md) |
| Boot stack & Secure Boot | Ubuntu-signed GRUB; `initramfs-tools` (or transitional initrd); separate DKMS key handling | Pure Dracut initramfs; AnduinOS-maintained GRUB (`anduinos-grub`, Btrfs + LUKS2 + Argon2) + Ubuntu-signed shim & kernels; unified machine-local MOK; UEFI `BootNext` direct Windows handoff; adaptive GRUB menu & 1080p-capped encrypted UEFI unlock with zero-write boot and `Shift`/`Esc` text-console fallback | [Boot Stack and Signing Architecture](./Install/Secure-Boot-Signing-Architecture.md), [GRUB Display Modes](./Skills/System-Management/GRUB-Display-Modes.md) |
| Swap & memory protection | Disk swapfile/partition (`vm.swappiness=60`); `systemd-oomd` without `uresourced` | Zram-first layered swap (50% RAM, LZ4, priority 100, `vm.swappiness=100`, `vm.page-cluster=0`) + disk swap; `uresourced` + scoped `systemd-oomd` with GUI controls | [Swap Control Strategy](./Skills/System-Management/Swap-Control-Strategy.md), [Desktop Resource Protection](./Skills/System-Management/Desktop-Resource-Protection.md) |
| Kernel, sysctl, I/O, systemd & Wi-Fi defaults | Default Ubuntu preemption & sysctl; `apparmor_restrict_unprivileged_userns=1`; percentage dirty ratios; manual/global `00` Wi-Fi regdomain | `preempt=full`; fixed `64 / 256 MiB` dirty writeback ceilings; `vm.max_map_count=2147483642`; `watermark_boost_factor=0` / `watermark_scale_factor=125`; `apparmor_restrict_unprivileged_userns=0`; TCP BBR + `fq` + TFO; `524,288` inotify; per-medium I/O schedulers (`none`/`mq-deadline`/`bfq`); `1000M` `journald` cap; `10s` user-session stop timeout; deprioritized background maintenance; automatic timezone Wi-Fi regdomain (`anduinos-network-tweaks`) | [Kernel, sysctl, I/O, systemd, and Wi-Fi defaults](#8-kernel-sysctl-io-systemd-and-wi-fi-defaults) |
| Gaming, controllers & Windows `.exe` migration | No preconfigured `ntsync`, controller udev rules, or `.exe` triage; native Steam pulls host `i386` | `ntsync` autoloaded (`/dev/ntsync`); `steam-devices` controller permissions; zero host `i386` (sandboxed Flatpak Steam/Bottles/ProtonUp-Qt); Feral `gamemode` preinstalled on 2.1+ (optional 1-click on 2.0); **Windows EXE Runner** (415 curated rules + sandboxed Bottles) | [Gaming, controllers, and Windows migration](#9-gaming-controllers-and-windows-migration) |
| Desktop, input & first-party tools | GNOME with Yaru theme, Ubuntu Dock, two-finger clickpad secondary click, and Ubuntu Settings | Wayland-only GNOME with 4 declarative layouts, 9 synced accents (GTK/Qt/Firefox), Windows-style bottom-right clickpad right-click (`click-method='areas'`), flat mouse acceleration, swappable `time-daemon` (`chrony`/`ntpsec`), and native GTK4/Libadwaita admin & local-AI apps | [Desktop session, input defaults, and first-party tools](#10-desktop-session-input-defaults-and-first-party-tools) |
| Telemetry & MOTD | `50-motd-news` contacts `motd.ubuntu.com`; Ubuntu Pro notices | `50-motd-news` replaced with a no-op stub; zero Canonical telemetry defaults, crash uploaders, or Ubuntu Pro prompts | [Telemetry, MOTD, and open-source transparency](#11-telemetry-motd-and-open-source-transparency) |

## What stays the same as Ubuntu

Before looking at differences, it helps to be clear about the compatibility boundary:

- **Shared Ubuntu APT archives and `.deb` compatibility**: AnduinOS tracks Ubuntu release suites (such as Ubuntu 26.04 LTS `resolute` for AnduinOS 2.0 LTS and Ubuntu 26.10 `stonking` for AnduinOS 2.1) and uses standard `apt` and `dpkg` package management. Most Ubuntu CLI utilities, libraries, developer toolchains, and documentation apply directly.
- **Ubuntu generic/HWE kernels and firmware ecosystem**: AnduinOS ships Ubuntu's officially signed kernels and hardware support stack rather than a custom-patched kernel fork.
- **Standard Linux desktop foundations**: `systemd`, `NetworkManager`, `PipeWire`, `Wayland`, `Flatpak`, `UFW`, and standard GNOME settings schemas work as expected.

## 1. System identity and minimal upstream override footprint

AnduinOS builds ~96 modular, declarative `.aosproj` packages on top of Ubuntu's archive. Across the entire operating system, **`base-files` is the only package that overrides an upstream Ubuntu package by the same name** (preserving upstream `Essential: yes`, `Pre-Depends: awk`, and `Multi-Arch: foreign` control headers). Everything else—kernel parameters, `sysctl.d`, `udev` rules, `systemd` drop-ins, desktop defaults, and first-party apps—ships in independent, inspectable, cleanly removable packages so routine Ubuntu security updates apply without package conflicts.

On an AnduinOS 2 installation, `/etc/os-release` identifies the operating system as AnduinOS while keeping the upstream Ubuntu suite codename:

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

- **Fixed, reviewable installation plan**: Before any destructive disk work starts, the installer inspects hardware read-only and shows a complete **Review** summary covering target disk, filesystem, Btrfs subvolumes, partition layout, account policy, optional software, Secure Boot state, and bootloader target. Once you confirm, the privileged executor runs that reviewed plan strictly as a fixed specification rather than reinterpreting form state mid-install.
- **Safety-gated Install alongside Windows**: When Windows is detected on a UEFI/GPT disk, the installer offers a dedicated **Install alongside Windows** route:
  - If enough unallocated space already exists (**25 GiB minimum**, **50 GiB+ recommended**), AnduinOS installs directly into that space without touching any Windows partition.
  - If no large unallocated space exists yet, the installer runs read-only `ntfsresize --info` safety checks on the primary Windows NTFS volume (skipping WinRE). If BitLocker/Device Encryption is active, Windows is hibernated or Fast Startup is enabled, the NTFS volume is unclean, or shrinking would require unsafe MFT metadata relocation, the installer **fails closed with no bypass** and displays step-by-step repair instructions. Only when every check passes does it unlock a single-slider split with live disk preview and explicit backup confirmation.
  - Existing EFI System Partitions are reused without overwriting Windows Boot Manager or WinRE, stale `AnduinOS` UEFI NVRAM entries pointing to removed ESPs are pruned automatically, the hardware clock is aligned for dual-boot, and GRUB hands off directly to Windows via UEFI `BootNext` instead of chainloading through GRUB.
  - In **Advanced: Manual Partitioning**, explicit resizing of plain NTFS or offline ext4 partitions applies the same read-only safety gates.
- **Btrfs-first with compression presets and `New OS` factory baselines**: Automatic and guided modes default to **Btrfs** with selectable compression presets (none, fast `Zstd 1`, balanced `Zstd 3` default, or save space `Zstd 6`), separating system, personal files, logs, snapshots, containers, and virtual-machine images into dedicated subvolumes and creating protected **New OS** System and Home recovery baselines at install completion for [Factory Reset](./Applications/System/Disk-Snapshots-Manager/Disk-Snapshots-Manager.md#factory-reset). Selecting **Ext4 (classic)** automatically removes the Btrfs snapshot manager so no non-functional rollback UI remains installed. The manual editor also offers **XFS** and **F2FS** for single-root layouts.
- **SSD/NVMe LUKS2 performance tuning (AnduinOS 2 Pro)**: Fresh LUKS2 full-disk encrypted installations on non-rotational drives (`queue/rotational == 0`) automatically configure `no-read-workqueue,no-write-workqueue,discard` in `/etc/crypttab` (and apply matching runtime flags during setup without baking hidden persistent flags into the LUKS2 header), eliminating `dm-crypt` workqueue overhead for substantially higher 4K random IOPS while leaving rotational HDDs unchanged. See [LUKS2 Disk Encryption Performance](./Skills/System-Management/LUKS2-Disk-Encryption-Performance.md).
- **Proactive UEFI Secure Boot guidance**: On UEFI machines where Secure Boot is currently disabled, the installer presents an upfront recommendation screen with a direct **Restart to UEFI Firmware Settings** button (or **Skip**) before touching disks. When Secure Boot is enabled, it provisions the machine-local MOK identity and queues first-boot enrollment automatically.
- **Offline-capable install, resilient online package ordering, and Wi-Fi migration**: The base OS installs fully offline. When online, the installer probes for a fast Ubuntu APT mirror, applies system updates **before** installing optional extended multimedia codecs (`anduinos-multimedia-codecs`) or Intel video acceleration (avoiding partial core-library upgrades against an older ISO base, with single-pass non-interactive `dpkg --configure -a` self-healing before aborting on genuine corruption), pulls language-specific input methods (such as AnduinOS Rime for Simplified Chinese), configures the `gamemode` group automatically on 2.1+, and migrates Live-session Wi-Fi profiles to the installed system.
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

Instead of Ubuntu's transitional Snap `firefox` package, AnduinOS ships `firefox-anduinos`, which repackages Mozilla's official upstream `.deb` from `https://packages.mozilla.org/apt` under written Mozilla trademark permission and declares `Conflicts: firefox` / `Replaces: firefox`. Firefox updates through standard APT without requiring `snapd`.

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

## 5. Storage, Btrfs snapshots, and Offline Recovery

Stock Ubuntu desktops default to an `ext4` root filesystem without integrated pre-upgrade snapshots, automatic NoCOW database/VM handling, or an independent graphical recovery partition.

### Default Btrfs layout, NoCOW policy, and built-in snapshot management

Supported fresh AnduinOS installations default to **Btrfs** with dedicated subvolumes (`@root`, separate Home subvolume, and `@snapshots`) and keep `/boot` inside the Btrfs root filesystem.

- **Automatic Btrfs NoCOW (`+C`) on high-churn paths**: `/usr/lib/tmpfiles.d/20-anduinos-btrfs-nocow.conf` (in `anduinos-system-tweaks`) applies `FS_NOCOW_FL` (`+C`) to existing high-write directories (`/var/lib/libvirt/images`, `/var/tmp`, `/var/lib/postgresql`, `/var/lib/mariadb`, `/var/lib/mysql`) on Btrfs filesystems without creating missing directories or touching container image stores (`/var/lib/containers`, `/var/lib/docker`) or `/home`.
- **Built-in [Disk Snapshots Manager](./Applications/System/Disk-Snapshots-Manager/Disk-Snapshots-Manager.md)** provides:
  - **Separate System and Personal Files histories**: Rolling back the operating system preserves your Home files; rolling back Personal Files preserves the current OS root.
  - **Automatic pre-DPKG snapshots**: System snapshots are created before real package transactions, alongside optional scheduled snapshots (with a default **40 GiB** minimum free-space guard).
  - **File Time Machine & Nautilus integration**: Right-clicking a local Home file or folder in Files provides **Previous Versions…** and **Restore Earlier or Deleted Files…** with cross-snapshot deleted file discovery, inline text diffs, side-by-side image comparison, and non-destructive copy recovery without restarting; administrators can also inspect historical `@root` files read-only via **View System File History…** and **Browse System Folder in Snapshots…**.
  - **Scheduled Btrfs integrity checks & S.M.A.R.T. health**: Automatic Btrfs scrubs run periodically on the root filesystem (30-day cycle, 50 MiB/s per-device limit, deferred on battery by default) alongside `smartmontools` drive health and online Scrub/Balance/Defrag controls under **Disk Info**.

See [Btrfs snapshots: a practical backup and recovery walkthrough](./Skills/System-Management/Btrfs-Backup-and-Recovery.md).

### Live USB Rescue Center (Community & Pro)

Every AnduinOS Live USB includes [Rescue Center](./Applications/System/Rescue-Center/Rescue-Center.md), an offline GTK4 recovery workspace that discovers installed AnduinOS systems read-only (including LUKS2 encrypted drives via passphrase or recovery key) so you can roll back `@root` snapshots, rebuild AnduinOS bootloaders without touching Windows, re-enroll a verified system's Secure Boot MOK after a motherboard swap or BIOS reset, browse/rescue files, or reset a forgotten password.

### Independent boot-time Recovery Environment (AnduinOS 2 Pro)

Fresh **AnduinOS 2 Pro** AMD64 and ARM64 installations created with **Erase disk** on a supported single-device Btrfs layout (both unencrypted and LUKS2-encrypted) reserve an unmounted **256 MiB** ext4 partition labelled **`AOS_RECOVERY`**.

If the installed system cannot boot—even when the installed kernel, initramfs, or startup services are damaged—selecting **AnduinOS Recovery Environment** in GRUB boots an independent signed Linux kernel, BusyBox, Rust offline recovery engine, and C/LVGL graphical snapshot browser (supporting touchpads, mouse wheels, and ThinkPad TrackPoint scrolling) to restore a working Btrfs snapshot without a Live USB or network connection.

See [Recovery Environment: Design and Maintenance](./Skills/System-Management/Recovery-Environment.md) and [AnduinOS Pro](./AnduinOS-Pro.md).

## 6. Boot stack, Dracut, GRUB policy, and Secure Boot

### Pure Dracut initramfs

AnduinOS 2 uses a pure **Dracut** initramfs stack (`anduinos-boot-tools`) rather than `initramfs-tools`. Administrators accustomed to editing `/etc/initramfs-tools/` and running `update-initramfs` should use Dracut configuration drop-ins and `dracut` / AnduinOS boot-tools workflows instead.

### AnduinOS-maintained GRUB with unified machine-local MOK signing

Starting with fresh 2.0.5 AMD64 and ARM64 installations, AnduinOS replaces Ubuntu's GRUB binary with an AnduinOS-maintained GRUB (`anduinos-grub`, `anduinos-shim-signed`, and `anduinos-secureboot-toolkit`) while **keeping Ubuntu's officially signed shim and kernels**:

- **Why**: Maintaining `anduinos-grub` preserves Btrfs, LUKS2, and Argon2 support inside GRUB so `/boot` can stay inside the Btrfs root filesystem alongside snapshots.
- **How Secure Boot works**: The installer generates one unique **machine-local unified signing key pair** on each installed computer (no shared private key is ever shipped in the ISO). That single MOK identity signs both the deployed GRUB EFI binary (via `sbsign`, validated by shim) and locally compiled DKMS modules (via `sign-file`, validated by the kernel).
- **First boot**: On Secure Boot systems, you confirm one guided MOK enrollment screen on the first restart after installation.

See [The AnduinOS Boot Stack and Secure Boot Signing](./Install/Secure-Boot-Signing-Architecture.md) and the [Secure Boot Guide](./Install/First-Boot-For-Secure-Boot.md).

### Adaptive GRUB menu policy & encrypted UEFI text-console controls

GRUB boot selection, wait timing, and display mode are managed through **Control Panel → Startup and Boot** (`/etc/default/grub.d/99-anduinos-control-panel.cfg`) rather than ad-hoc edits to `/etc/default/grub`:

- **Automatic wait time** (default) adapts to storage and OS count: **3 seconds hidden** on single-OS ext4 (where GRUB environment writes work), **3 seconds visible** on single-OS Btrfs/LUKS/LVM (so recovery and kernels stay reachable without relying on GRUB `grubenv` writes), and **10 seconds visible** when multiple operating systems are detected.
- Selecting an explicit **`0 seconds`** normal wait time works even on dual-boot machines without zeroing `GRUB_RECORDFAIL_TIMEOUT` (which remains 30 seconds for interrupted-boot recovery when supported).
- **1080p-capped graphical LUKS2 unlock & zero-write text-console fallback**: On encrypted UEFI installations, `anduinos-grub` caps graphical unlock at `1920x1080,auto` (sharp on 4K/HiDPI screens while falling back to firmware native GOP on smaller or low-VRAM displays, or UEFI `console` if `gfxterm` fails) and never writes to the ESP during boot. Holding **Shift** during startup—or pressing **Esc** during the silent 1-second startup window—forces one-shot UEFI text-console mode for that boot, and **Control Panel → Startup and Boot → Boot display → Text console (compatibility)** persists text mode via `/boot/efi/EFI/AnduinOS/unlock-grubenv`.

See [GRUB boot menu: default operating system and display](./Skills/System-Management/GRUB-Boot-Menu.md) and [GRUB Display Modes](./Skills/System-Management/GRUB-Display-Modes.md).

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

AnduinOS enables **`anduinos-uresourced`** by default (`/etc/uresourced.conf`), reserving cgroup v2 `MemoryMin` (**250 MiB** by default, within a shared 10% physical RAM budget across active users) and prioritizing CPU/I/O for the active desktop session and foreground application. At the same time, AnduinOS scopes `systemd-oomd` to monitor application and background groups at **80% memory PSI for 20 seconds** while keeping the desktop session itself outside those two monitored groups, with GUI controls under **Virtual Memory Control → Memory Protection** (including one-click recovery if `anduinos-uresourced` was ever removed).

See [Desktop Resource Protection](./Skills/System-Management/Desktop-Resource-Protection.md).

## 8. Kernel, sysctl, I/O, systemd, and Wi-Fi defaults

### Interactive kernel parameters (`anduinos-kernel-parameters`)

`/etc/default/grub.d/99-anduinos-desktop.cfg` appends:

- `preempt=full` — enables full dynamic preemption on the Ubuntu generic/HWE kernel for lower interactive desktop latency without requiring a separate `lowlatency-kernel` package.
- `plymouth.ignore-serial-consoles` — preserves the graphical boot splash when firmware also exposes a serial console (kernel consoles and serial gettys remain unaffected).

For inspecting or customizing boot-time GRUB parameters, see [Update Kernel Parameters](./Skills/System-Management/Update-Kernel-Parameters.md).

### Desktop sysctl defaults (`anduinos-system-tweaks`)

`/etc/sysctl.d/60-anduinos-tweaks.conf` applies several notable departures from stock Ubuntu defaults:

| Setting | AnduinOS value | Practical effect compared to Ubuntu |
| --- | --- | --- |
| `vm.dirty_background_bytes` / `vm.dirty_bytes` | `67108864` (64 MiB) / `268435456` (256 MiB) | Replaces Ubuntu's percentage-based ratios (`10%` / `20%`) with fixed ceilings, preventing "stuck at 99%" USB and large-file copy stalls on 32 GB+ RAM machines. |
| `vm.watermark_boost_factor` / `vm.watermark_scale_factor` / `vm.vfs_cache_pressure` | `0` / `125` / `50` | Smooths background page reclaim under memory pressure while retaining directory/inode caches longer. |
| `vm.max_map_count` | `2147483642` | Raises the memory-mapping ceiling well above Ubuntu's `1048576` default for modern Proton/Wine games and heavy containers. |
| `kernel.apparmor_restrict_unprivileged_userns` | `0` | Relaxes Ubuntu 24.04+'s restriction on unprivileged user namespaces so AppImages and Electron sandboxes work without per-application AppArmor workarounds. |
| `net.core.default_qdisc` / `net.ipv4.tcp_congestion_control` / `net.ipv4.tcp_fastopen` | `fq` / `bbr` / `3` | Enables TCP BBR congestion control, Fair Queueing, TCP Fast Open, and 2.5 MB socket buffers (`rmem_max` / `wmem_max = 2500000`) by default. |
| `fs.inotify.max_user_instances` / `max_user_watches` / `max_queued_events` | `524288` | Prevents file-watcher exhaustion in IDEs, build watchers, and file-sync clients. |

*(Note: `vm.swappiness` in `60-anduinos-tweaks.conf` is superseded by higher-numbered Swap Control `sysctl.d` files when Zram is active. Mainline kernel defaults that were tested and deliberately **kept unchanged**—including `kernel.nmi_watchdog = 1` and MGLRU `min_ttl_ms = 0`—are explained alongside the full `sysctl.d` hierarchy and server profile comparison in [System Tweaks and Sysctl](./Skills/System-Management/System-Tweaks-and-Sysctl.md).)*

### Per-medium I/O schedulers & systemd service policies (`anduinos-system-tweaks`)

- **Automatic block I/O schedulers**: `/usr/lib/udev/rules.d/60-anduinos-io-scheduler.rules` assigns `none` on NVMe drives for lowest latency, `mq-deadline` on non-rotational SATA/SCSI SSDs, eMMC, and SD media, and `bfq` on rotational HDDs to preserve desktop interactivity under heavy disk I/O.
- **Bounded persistent journal**: `/usr/lib/systemd/journald.conf.d/20-anduinos.conf` sets `SystemMaxUse=1000M` so logs never bloat SSDs or Btrfs snapshots, leaving `/etc/systemd/journald.conf.d/` free for local overrides.
- **Faster user-session shutdown**: `/usr/lib/systemd/user.conf.d/20-anduinos-shutdown-timeout.conf` bounds hung user desktop services to `DefaultTimeoutStopSec=10s` on logout/shutdown while keeping PID 1 system services at the upstream `90s` default (with a dedicated drop-in for `spice-vdagentd.service`).
- **Deprioritized background maintenance**: Drop-ins under `/usr/lib/systemd/system/{apt-daily,apt-daily-upgrade,dpkg-db-backup}.service.d/20-anduinos-low-priority.conf` assign `CPUWeight=20`, `IOWeight=20`, and `Nice=10` (and `CPUWeight=20`, `IOWeight=20` on `man-db.service`, preserving upstream `Nice=19` and idle I/O class) so maintenance yields cleanly to active desktop sessions while running at full speed when idle.
- **Flexible NTP daemon choice**: `anduinos-desktop-core` depends on `systemd-timesyncd | time-daemon`, so replacing `systemd-timesyncd` with `chrony` or `ntpsec` never cascade-removes desktop metapackages.

### Automatic Wi-Fi regulatory domain (`anduinos-network-tweaks`)

Stock Ubuntu leaves the kernel wireless regulatory domain at the restrictive global `00` fallback unless manually configured. AnduinOS recommends the standalone, independently removable `anduinos-network-tweaks` package (`/usr/lib/udev/rules.d/85-iw-regulatory.rules`, `iw-set-regdomain.service`, `iw-set-regdomain.path`), which automatically derives an ISO 3166-1 country code offline from `/etc/localtime` (`/usr/share/zoneinfo/zone.tab`) or an explicit `/etc/iw-regdomain` (`COUNTRY=XX`) override—unlocking compliant 5 GHz and 6 GHz channels at boot, on USB Wi-Fi hotplug, or on timezone change while exiting cleanly as a no-op on wired hosts, VMs, or `Etc/UTC`. Manageable via **Control Panel → Network and Internet → Wireless Region** or CLI; see [Wi-Fi Regulatory Domain](./Skills/System-Management/Wi-Fi-Regulatory-Domain.md).

## 9. Gaming, controllers, and Windows migration

AnduinOS prepares the base OS for gaming and Windows transitions without bloating the host with 32-bit `i386` multiarch packages or system-wide Wine installs:

- **Automatic `ntsync` kernel driver**: `/usr/lib/modules-load.d/anduinos-ntsync.conf` loads Linux's mainline `ntsync` synchronization primitives module on 2.0/2.1+ (exposing `/dev/ntsync` `0666`) for lower Wine/Proton frame-pacing overhead with zero idle daemons.
- **Out-of-the-box game controller permissions**: `anduinos-desktop` recommends upstream `steam-devices` (`/usr/lib/udev/rules.d/60-steam-input.rules`, `60-steam-vr.rules`), granting active desktop sessions HID/`/dev/uinput` permissions for PlayStation, Nintendo Switch, Valve, VR, and third-party controllers without preinstalling Steam (optional Xbox Bluetooth `xpadneo` driver is one click away in Driver Center).
- **Zero host `i386` gaming hub & Feral GameMode**: **Control Panel → Hardware and Drivers → Gaming** checks GPU/controller/`ntsync`/`vm.max_map_count` readiness, installs sandboxed Flatpak **Steam**, **Bottles**, and **ProtonUp-Qt** (which bundle their own 32-bit Vulkan/GL runtimes so host `i386` is never added), manages native 64-bit **Feral GameMode** (preinstalled with automatic `gamemode` group setup on AnduinOS 2.1+, one-click optional install on 2.0), and provides a reversible Intel split-lock toggle (`/etc/sysctl.d/80-anduinos-gaming.conf`). See [Control Panel → Gaming](./Applications/System/Control-Panel/Control-Panel.md#gaming).
- **Windows EXE Runner (`anduinos-exe-runner`)**: Double-clicking a Windows `.exe` or `.msi` matches against **415 curated rules** covering 500+ popular Windows installers across all 29 languages—pointing directly to verified native Linux apps on Flathub or official web/Linux downloads when available, and guiding sandboxed **Bottles** setup when a Windows binary is genuinely needed. See [Windows EXE Runner](./Applications/System/Windows-EXE-Runner/Windows-EXE-Runner.md).

## 10. Desktop session, input defaults, and first-party tools

- **Wayland-only GNOME session**: AnduinOS runs a GNOME Wayland session (with XWayland for legacy X11 applications) and does not ship an Xorg desktop session.
- **Declarative layouts, theme sync, and Windows-familiar input defaults**: Instead of Ubuntu's Yaru + side-dock layout, AnduinOS configures GNOME with four declarative layouts (**Classic**, **Separated**, **Centered**, **GNOME**), nine accent colors synchronized across GNOME Shell, GTK, Qt, icons, wallpapers, and Firefox (`anduinos-theme-sync`), flat mouse acceleration (`accel-profile='flat'`), and Windows-style bottom-right corner clickpad right-click (`org.gnome.desktop.peripherals.touchpad` `click-method='areas'`, switchable back to two-finger push anytime in GNOME Settings). Installing another desktop environment is not officially supported as an integrated replacement; see the [compatibility FAQ](./Install/Compatibility-FAQ.md).
- **First-party GTK4 / Libadwaita administration & local-AI tools**: Rather than scattering tasks across command-line tools or Ubuntu-specific dialogs, AnduinOS ships a cohesive native suite (preserving Zero-CSS Libadwaita usability across 29 languages):
  - [Welcome Center](./Applications/System/Welcome-Center/Welcome-Center.md) — initial setup, theme/layout preview, Flathub catalog refresh, and quick toggles.
  - [Control Panel](./Applications/System/Control-Panel/Control-Panel.md) — centralized system, APT/Flathub mirror switching, GRUB boot & display settings, Wireless Region, Gaming, Voice Typing, and on-device AI (`Why AI`).
  - [Driver Center](./Applications/System/Driver-Center/Driver-Center.md) — unified GPU (including offline open-source NVIDIA switch and unbound-driver diagnostics), non-GPU `ubuntu-drivers` hardware (Intel IPU6/IPU7 cameras, Wi-Fi/Ethernet, VM guests, OEM), audio, printing, controller, firmware, and Secure Boot MOK health hub.
  - [Disk Snapshots Manager](./Applications/System/Disk-Snapshots-Manager/Disk-Snapshots-Manager.md) and [Virtual Memory Control](./Applications/System/Virtual-Memory-Control/Virtual-Memory-Control.md) — graphical Btrfs snapshot/scrub/S.M.A.R.T., Live Hardware Memory Map, Zram/Zswap/Swap, and `uresourced` controls.
  - [AnduinOS Appearance](./Applications/System/AnduinOS-Appearance/AnduinOS-Appearance.md), [Firewall Configuration](./Install/Enable-Firewall.md) (`anduinos-ufwall-gtk`), [YubiKey Security Center](./Applications/System/YubiKey-Security-Center/YubiKey-Security-Center.md), [Windows EXE Runner](./Applications/System/Windows-EXE-Runner/Windows-EXE-Runner.md), and terminal [Bash Command Suggestions](./Applications/System/Bash-Command-Suggestions/Bash-Command-Suggestions.md) (Rust offline prediction engine).

## 11. Telemetry, MOTD, and open-source transparency

- **No MOTD phone-home or Ubuntu Pro ads**: AnduinOS's `base-files` replaces `/etc/update-motd.d/50-motd-news` with an `exit 0` no-op stub so terminal and SSH logins never contact `motd.ubuntu.com` or fetch remote promotional text. Canonical telemetry defaults, crash uploaders (`whoopsie`/`apport`), and Ubuntu Pro promotional notices are blocked by CI policy and not shipped.
- **End-to-end open-source build chain**: All modular OS packages ([AnduinOS-Packages](https://github.com/AiursoftWeb/AnduinOS-Packages)), the declarative ISO builder ([AnduinOS-2](https://github.com/AiursoftWeb/AnduinOS-2)), and the [APKG](https://github.com/AiursoftWeb/Apkg) packaging toolchain ([APKG guide](./Apkg/Introduction.md)) are publicly open-source.

---

For a broader, side-by-side comparison of AnduinOS defaults against Ubuntu, Linux Mint, and Zorin OS, see the [distribution comparison](https://www.anduinos.com/Compare.html).
