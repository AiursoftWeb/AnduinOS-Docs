# Disk Snapshots Manager

**Disk Snapshots Manager** (**AnduinOS Time Machine**) provides fast local recovery for supported AnduinOS Btrfs installations. It keeps operating-system snapshots (`@root`) and Personal Files snapshots (`@home`) strictly separate: an ordinary system rollback leaves your Home files untouched, while recovering a deleted or modified personal file never requires restarting or rolling back the operating system. Factory reset additionally offers an explicit choice to reset Home, as described below.

!!! warning "Snapshots are not independent backups"

    Snapshots normally live on the same physical disk as the running system. They protect against a broken update, misconfiguration, accidental overwrite, or file deletion, but they cannot survive disk failure, theft, or loss of the computer. Always keep an independent copy of important data on an external drive or remote backup service.

The application is preinstalled on supported Btrfs installations and follows AnduinOS's **Glass Card** design in both Dark and Cool Mist Light modes across all 29 supported languages. It is not used on Ext4 installations because Ext4 does not provide the required Btrfs subvolume and snapshot model.

Open **Disk Snapshots Manager** from the Start Menu or via **Control Panel → Backup and Recovery → System Snapshots**. The left sidebar organizes the workspace into two snapshot views (**System Snapshots** and **User Data**) and three management sections (**Auto Snapshot Settings**, **Disk Info**, and **Settings**), with a live **System storage** indicator pinned at the bottom.

## System Snapshots

The **System Snapshots** page manages immutable snapshots of the operating system (`@root`). Snapshots are grouped chronologically (**Today**, **Yesterday**, **This Week**, **Earlier**, and **Factory Recovery Point**). Each card displays the snapshot title, trigger badge (**Manual**, **Before Package Change**, **Scheduled**, or **Factory Baseline**), protection badge (**Keep Forever** or **Protected**), kernel version, total package count, and—for package-change snapshots—a **`+N pkgs`** delta badge.

![System Snapshots workspace showing time-grouped snapshot cards, package delta badges, inline Browse and Roll Back actions, and live System storage](images/system-recovery.png)

Use the toolbar at the top of the page to:

- Select **Create Snapshot Now** before making a risky driver, kernel, or configuration change.
- Open **Auto Snapshot Settings** to adjust scheduled and pre-package snapshot rules.
- Filter instantly with **Search by name, kernel, or reason…**.
- Toggle batch selection mode (checkmark button) to delete multiple unprotected snapshots in a single authenticated helper transaction.

Each snapshot card provides inline **Browse** (to inspect historical `@root` files read-only without restarting) and **Roll Back…** actions, plus a menu for **Properties**, **Rename**, **Keep Forever** / **Remove Protection**, and **Delete**.

### Roll back the operating system

Use **Roll Back…** when an update or system configuration change has made AnduinOS unstable or unusable.

1. Save your current work and close applications.
2. Select the target system snapshot and choose **Roll Back…**.
3. Review the confirmation summary carefully and authenticate when requested.
4. Wait for Disk Snapshots Manager to verify the snapshot and prepare the one-shot recovery boot entry (**Start snapshot rollback (one-time)**).
5. Restart when prompted. Once rollback preparation is armed, AnduinOS starts an automatic **60-second restart countdown** to avoid new writes to the outgoing system root.
6. Let the recovery boot and subsequent target boot finish without interrupting power.

Before switching the active root subvolume, the recovery engine creates and protects a safety snapshot of the current system. If the restored boot cannot confirm success, a subsequent recovery-hook boot automatically reverts to the protected previous root. Every healthy system snapshot remains reusable after rollback.

!!! note "Personal Files are preserved during system rollback"

    An ordinary system rollback changes only the operating-system root (`@root`) and deliberately leaves Personal Files (`@home`) untouched so a driver or package rollback never discards newer documents. To recover older or deleted personal files without restarting, use **User Data** or **File Time Machine** below.

## Factory reset

Factory reset returns system files, installed packages, and system settings to the initial installed **New OS** state. That state is captured after the installer finishes applying your selected configuration and optional package changes; it is not a fresh download of a newer release.

### Requirements

- A supported AnduinOS Btrfs layout with a healthy installer-created **New OS** system snapshot.
- An installed Disk Snapshots Manager that supports the factory-reset workflow.
- Enough available disk space to create the current-system safety snapshot and recovery files.
- A recovery boot configuration that passes the manager's readiness checks.
- For **Roll back user data** or **Delete all snapshot history**, a healthy initial **New OS** Home recovery point as well.

The installer creates protected **New OS** baselines in both **System Snapshots** and **User Data** on supported Btrfs installations. Automatic cleanup never removes them, and they cannot be renamed or unprotected. Deliberate deletion requires an explicit warning confirmation because it disables factory recovery for that scope.

### Choose what to reset

**Roll back user data** and **Delete all snapshot history** are unchecked by default. Leave both unchecked to preserve current Home files and user settings.

1. Back up any files you want to keep to another device or cloud service, save your work, and close applications.
2. Open **Control Panel → Backup and Recovery → Factory Reset**. Control Panel launches Disk Snapshots Manager, which verifies readiness and prepares the operation.
3. Review the confirmation dialog. Leave **Roll back user data** unchecked to keep Home intact, or enable it only if you intend to restore all users' Home files and settings to the initial installed baseline.
4. To remove snapshot history as well, select **Delete all snapshot history**. This automatically enables **Roll back user data**.
5. Select **Reset and Restart** and authenticate when requested. The manager creates safety snapshots of the affected scopes before arming recovery.
6. Once armed, the computer restarts automatically within 60 seconds. Do not interrupt power until recovery and the target boot complete.

| Choice | System files and packages | Home files and user settings | Managed System and Home snapshot history |
| --- | --- | --- | --- |
| Default reset | Restored to New OS | Preserved | Preserved |
| Roll back user data selected | Restored to New OS | Restored to the initial Home baseline | Preserved |
| Delete all snapshot history selected | Restored to New OS | Restored to the initial Home baseline | Only the two New OS factory recovery points remain |

Home reset affects the shared `@home` subvolume, including other local users' Home directories. With **Delete all snapshot history**, deletion begins only after the restored System and Home boot is confirmed: it removes all managed non-factory snapshots (including pinned snapshots and the reset's safety snapshots) while preserving both **New OS** recovery points for future resets. Interrupted cleanup retries automatically and pauses new snapshot creation until finished. Once history deletion starts, it cannot be cancelled or reverted.

This workflow is a snapshot-based reset, not a secure disk erasure procedure for selling or disposing of a device. Separate disks, persistent logs, container stores, and virtual-machine images lie outside the managed System and Home snapshot scope.

If the factory Home baseline is missing or damaged, **Roll back user data** and **Delete all snapshot history** are unavailable. See [recovery troubleshooting](../../../Install/Troubleshoot-Updates-and-Recovery.md) if readiness checks report insufficient space or boot-configuration issues.

## User Data

The **User Data** page manages independent snapshots of `@home` so you can browse and recover documents, photos, and project folders without touching system updates.

![User Data workspace with Browse & Recover Files hero button, active Time Machine status banner, and grouped Home snapshots](images/user-data.png)

- Select **Browse & Recover Files** at the top of the page to jump directly into **File Time Machine** for your latest Personal Files snapshot.
- Select **Create Snapshot Now** before making major edits or cleanups in your Home folder.
- Select **Browse Files** on any individual snapshot card to open **File Time Machine** at that point in time, or open its `…` menu for **Properties**, **Rename**, **Keep Forever**, **Delete**, or whole-Home **Roll Back**.

Personal Files browsing is strictly confined to the authenticated user's own Home directory; one user cannot browse another local user's Home history.

### Roll back user data

Choose **Roll Back** from a Home snapshot's `…` menu, authenticate as an administrator, and confirm the restart to roll back the entire `@home` subvolume without replacing the operating system. This affects **all users' Home files and settings**, creates a Home safety snapshot first, and preserves snapshot history.

Home rollback requires matching local account paths and UID/GID ownership; nested Btrfs subvolumes inside `/home` block whole-Home rollback because ordinary snapshots do not recursively capture nested subvolumes. For individual lost or modified documents, prefer **File Time Machine** below.

## File Time Machine and File History

**File Time Machine** is the dedicated read-only browser for exploring historical versions of your folders and files, comparing changes against your live disk, and recovering copies safely without restarting.

![File Time Machine in Cool Mist Light mode showing Deleted and Changed badges, multi-selection total size readout, and Side-by-Side visual image compare](images/file-history.png)

### Navigate across time and find deleted files

- **Snapshot Switcher:** Use the `<` / `>` arrows or snapshot dropdown in the titlebar to step backward and forward across snapshots while staying in the same folder.
- **This Snapshot vs. Deleted Across History:** Switch to **Deleted Across History** to scan all available snapshots at once and surface every file that was previously deleted from the current folder—sorted newest first with the snapshot where each file was last seen—without manually hunting snapshot by snapshot.
- **Status & Category Filters:** Narrow any folder view with the **All**, **Deleted**, and **Changed** status pills, the file-category filter (**All files**, **Documents**, **Images**, **Audio & Video**, **Archives**), and instant folder search.
- **Large Directories:** Folders with thousands of files render incrementally in bounded batches (showing a **Show more (N remaining)** button at the bottom of the current page) with adaptive search debouncing so the window stays responsive and low on memory.

### Preview and compare before recovering

Select any item in the list to inspect it in the right-hand **File Inspector** before restoring:

- **Text & Code Preview:** Displays UTF-8 text and source files immediately using strict streaming read limits (displaying **Showing preview excerpt** for oversized files so previews never exhaust memory).
- **Visual Image Compare:** Displays snapshot images inline; for images modified since the snapshot, toggle **Side-by-Side** to compare the historical **Snapshot** image directly next to the **Live** file on disk with byte-size and timestamp deltas.
- **Single-File Version History & Unified Diff:** Click **Versions** in the Inspector (or open **Previous Versions…** from Files) to inspect a deduplicated timeline of every revision where a file actually changed. Switch between **Preview** and **Diff vs Current** to read line-by-line unified text diffs (`-N lines` / `+N lines`) or side-by-side image diffs, **Open Temporary Copy**, **Restore as Copy**, **Save As…**, or use the guarded **Replace Current…** action (which atomically replaces the file while keeping a backup copy on conflict).

### Non-destructive recovery and cancellation

File Time Machine never overwrites live files automatically:

- Check one or more items (or **Select all**) to see the total item count and byte size (for example, `Showing 8 items · 8 selected (200.03 MiB)`).
- Click **Restore Copy Here** to restore deleted files back to their original names and save modified/existing files alongside them with a safe timestamped name (for example, `wallpaper-edit (Restored 2026-12-30 13-44).png`), or click **Recover to…** / **Recover This Folder…** to export to a different destination.
- During multi-file or large recoveries, the header shows a **Restoring…** badge while the footer tracks live item progress, percentage completion, and a red **Stop Recovery** button that safely cancels remaining items without corrupting already written files.
- Once finished, click **Open in Files** to open the target folder and highlight the recovered items directly in Nautilus.

## System File History (`@root`)

Administrators (members of `sudo` or `root`) can also inspect historical system files and configuration—such as `/etc/fstab`, `/etc/hosts`, or `/etc/apt/`—across `@root` snapshots without rebooting or performing a full system rollback.

![System File History for /etc/fstab showing the Administrator Read-Only Lease badge, @root snapshot timeline, Diff vs Live System, and Safety Boundary notice](images/system-file-history.png)

Open System File History by clicking **Browse** on any card in **System Snapshots**, or by right-clicking a system file or folder in Files (Nautilus) as an administrator:

- **One-time Window Lease:** Authenticating once via Polkit grants a read-only browse lease bound to your process (`UID`, `PID`, and process start time) for that window, shown by the **System Snapshot · Administrator Read-Only Lease** banner. The lease releases automatically when the window closes.
- **Diff vs Live System:** Compare historical `@root` configuration files directly against the currently running system (`-N lines` / `+N lines`), copy historical file contents to the clipboard with **Copy Snapshot Content**, or jump into the containing directory with **Browse `<dir>` in Snapshot**.
- **Strict Safety Boundary:** Desktop browsing never overwrites live `@root` files directly. Use **Export Copy to Home…** (or **Copy Selected to…** / **Copy This Folder…** in folder view) to save an unprivileged read-only copy into your Home folder for manual review, or click **Roll Back System…** to perform an atomic, transaction-protected System Rollback on restart.
- **Excluded Paths:** Virtual, runtime, and non-`@root` paths—including `/home`, `/proc`, `/sys`, `/dev`, `/run`, `/tmp`, `/.snapshots`, `/mnt`, `/media`, `/lost+found`, `/cdrom`, `/var/tmp`, `/var/run`, `/var/log`, `/var/lib/containers`, `/var/lib/libvirt`, and `/boot/efi`—as well as symbolic links and special files (FIFOs, sockets, device nodes) are excluded from system file browsing.

## Open history directly from Files (Nautilus)

Disk Snapshots Manager integrates directly with Files (Nautilus) so you can inspect history right where you work:

| Location | Selection in Files (Nautilus) | Context menu action | Opens |
| --- | --- | --- | --- |
| Local `@home` | Single regular file | **Previous Versions…** | Single-file Version History timeline + live Diff / Visual Compare |
| Local `@home` | Folder, empty folder background, or multiple items in one folder | **Restore Earlier or Deleted Files…** | **File Time Machine** focused on that folder (including **Deleted Across History**) |
| Local `@root` (administrators only) | Single regular file outside excluded prefixes | **View System File History…** | **System File History** timeline + **Diff vs Live System** |
| Local `@root` (administrators only) | Folder or empty folder background outside excluded prefixes | **Browse System Folder in Snapshots…** | Administrator read-only `@root` snapshot browser for that directory |

The Nautilus extension performs zero snapshot I/O and never contacts the privileged helper directly—it only activates the session application with the selected URI. Remote/GVfs locations, Trash, external mounts, symbolic links, and special files are hidden automatically.

<a id="automatic-snapshots-and-cleanup"></a>
## Auto Snapshot Settings

Open **Auto Snapshot Settings** in the sidebar (or select **Auto Snapshot Settings** at the top of **System Snapshots**) and switch between the **System Snapshots** and **User Data** tabs to configure each scope independently.

You can configure:

- whether automatic snapshots are created;
- the freshness interval, from 1 to 24 hours;
- whether old snapshots are cleaned automatically;
- how long to keep every snapshot;
- daily, weekly, monthly, and yearly representatives; and
- **Disk Space Protection → Minimum free space**, shared by the System and Home automatic-snapshot settings.

If the computer is asleep or powered off when a snapshot was due, the scheduler creates at most one catch-up snapshot on its next check, provided the creation checks pass. Protected snapshots and snapshots involved in an active recovery transaction are never removed by automatic cleanup.

### Free-space protection

![Auto Snapshot Settings showing scheduled snapshots, package-change triggers, and Disk Space Protection](images/automatic-snapshots.png)

The minimum free space defaults to **40 GiB**. When available filesystem space falls below the configured threshold, the scheduler skips creating new scheduled snapshots while enabled retention cleanup still runs according to its normal rules (without deleting protected snapshots). Creation resumes automatically on a later check once free space recovers.

When paused, **Auto Snapshot Settings** and the snapshot list banner clearly indicate **Automatic snapshots paused** for the affected scope, and a single desktop notification explains the pause. On smaller disks, review this limit deliberately; setting it to **0** disables this additional scheduled-snapshot guard while preserving the recovery engine's own transaction-safety checks.

This threshold does not block manual snapshots, package-transaction snapshots, installer-created factory baselines, or safety snapshots required for a recovery transaction.

AnduinOS also creates a system snapshot before every real DPKG package transaction by default. You can configure pre-change and post-change package snapshots under **Auto Snapshot Settings → Package Changes**, and adjust desktop notification preferences under **Settings**.

## Snapshot protection, deletion, and size

Ordinary protected snapshots (**Keep Forever**) are excluded from automatic cleanup while protected. Other manual, automatic, and package-change snapshots participate in automatic cleanup according to the configured retention buckets. Factory baselines follow the additional rules described under [Factory reset](#factory-reset).

Btrfs snapshots share unchanged data extents. Do not add the apparent sizes of multiple snapshots together as though each were a full copy. Open **Properties** on a snapshot to inspect its available size details. Enabling Btrfs quota accounting can provide shared and exclusive subvolume sizes, though its initial scan may take time.

The **System storage** card at the bottom of the left sidebar reports live space usage and remaining percentage of the Btrfs filesystem. When free space runs low, delete unneeded unprotected snapshots or adjust retention inside Disk Snapshots Manager—never remove files inside internal snapshot storage directories manually.

## Disk Info

Open **Disk Info** in the sidebar to access three dedicated sub-tabs at the top of the page: **Maintenance** (on-demand Btrfs Scrub, Balance, and Home Defragmentation), **Disk Health** (integrity check schedule and hardware S.M.A.R.T. reporting), and **File System** (live mounted Btrfs properties).

### File system information

Select **Disk Info → File System** to inspect the mounted root Btrfs filesystem.

![Disk Info File System tab showing live mounted Btrfs properties](images/filesystem-information.png)

The page reports physical data redundancy, duplicated filesystem metadata, transparent compression, SSD discard behavior, quota accounting, and whether content-based deduplication is managed. These are live properties of the mounted filesystem, not generic recommendations for another disk.

### Disk health and maintenance

Select **Disk Info → Maintenance** to start manual online integrity checks (**Start Scrub**), reclaim underused block groups (**Start Balance**), or defragment `/home` files (**Defragment…**). Select **Disk Info → Disk Health** for two complementary reliability views for the system drive: **File System Integrity** (Btrfs checksum verification) and **System Drive Health** (hardware S.M.A.R.T. reporting).

#### File system integrity

On supported Btrfs installations, AnduinOS periodically verifies the checksums of allocated data and metadata on the root Btrfs filesystem and automatically repairs damaged copies when a valid redundant copy exists (such as duplicated metadata or RAID1 data).

- **Scope:** Automatic checks cover only the root Btrfs filesystem (deduplicated once per filesystem UUID across `/`, `/home`, `/.snapshots`, and `/var/log`). Separate Btrfs data disks, external drives, and non-Btrfs (such as Ext4) installations are never scanned automatically.
- **Schedule and initial grace period:** Automatic integrity checks are enabled by default on a **30-day** cycle. Newly installed systems wait through the initial 30-day grace period and display a neutral **Not checked yet** status rather than claiming a healthy result before the first full check finishes.
- **Low background impact:** Background checks enforce a per-device read speed limit (default **50 MiB/s**, adjustable from 10 to 500 MiB/s under **Disk Info → Disk Health**) and defer on battery power by default. If a computer switches to battery power or goes to sleep during a check, the check pauses safely and resumes automatically later. Explicitly cancelling a check waits until the next scheduled cycle. Turning off automatic checks never disables manual checks.
- **Notifications:** Clean checks, battery deferrals, sleep interruptions, and user cancellations stay silent. If corrupted data is detected and automatically repaired, Disk Snapshots Manager displays a notification because data corruption is still an early hardware reliability warning. If uncorrectable errors are found, a persistent critical notification advises backing up important files and checking the drive. Alerts from checks that finish while no desktop session is active are delivered once on the next login. Historical integrity alerts are bounded to at most 8 retained entries (prioritizing higher-severity events) rather than unlimited history.
- **Limits:** Online integrity checks cannot repair data when no valid redundant copy exists (for example, single-copy user data on a single drive), do not provide ordinary data checksum verification for files marked `NODATASUM` (such as `nocow` files), never remount a read-only filesystem writable, and never run offline repair tools automatically. Integrity checks and S.M.A.R.T. monitoring complement each other, but neither replaces an independent backup.

#### System drive health (S.M.A.R.T.)

The **Disk Info → Disk Health** tab reports physical drives backing the current root Btrfs filesystem. It summarizes S.M.A.R.T. health, temperature, power history, SSD endurance, NVMe warnings, data read and written, and relevant error counters when the device supplies them.

![Disk Info Disk Health tab showing S.M.A.R.T. health for the system NVMe drive](images/disk-health.png)

A healthy result means no important warning was reported at the time of the check. It does not replace backups or guarantee that a drive cannot fail. Unsupported, unavailable, and incomplete S.M.A.R.T. reports are shown separately rather than treated as healthy values.

## Choose the right recovery method

| Situation | Recommended method |
| --- | --- |
| A package or driver update broke the system | **System Snapshots** → **Roll Back…** |
| The installed system cannot boot, but GRUB and snapshot storage remain readable | [Independent Recovery Environment](../../../Skills/System-Management/Recovery-Environment.md), on supported installations |
| A personal document or image was edited or accidentally deleted | Right-click in Files (**Previous Versions…** / **Restore Earlier or Deleted Files…**) or **User Data → Browse & Recover Files** (**Deleted Across History**) |
| You want to compare or export an earlier `/etc` system configuration file without rolling back the whole OS | Right-click in Files as an administrator (**View System File History…**) or **System Snapshots → Browse**, then **Export Copy to Home…** |
| Return a supported installation to its initial system state | **Factory Reset**, preserving Home by default |
| Also return Home files and settings to their initial state | **Factory Reset** with **Roll back user data**, after independent backup |
| The internal disk failed or the computer was lost | Independent external or cloud backup |
| An Ext4 installation needs file protection | Deja Dup, cloud sync, or another backup tool |

## Advanced: architecture, on-disk files, and CLI management

This section documents the exact Btrfs layout, installed files, configuration paths, CLI commands, and removal behavior of `anduinos-btrfs-snapshots-manager` so advanced users and administrators can audit, script, troubleshoot, or cleanly remove the subsystem without relying on the GUI.

!!! note "Btrfs-only scope"

    Disk Snapshots Manager requires the supported AnduinOS Btrfs subvolume layout on the root filesystem. On **Ext4** installations (or custom Btrfs layouts missing the required subvolumes), snapshot creation, File Time Machine, System File History, and Factory Reset are unavailable.

### Btrfs subvolume layout and snapshot store

Supported installations mount six Btrfs subvolumes from the same root Btrfs filesystem:

| Mount point | Btrfs subvolume | Role in snapshot and rollback scope |
| --- | --- | --- |
| `/` | `/@root` | Operating system root; snapshotted by **System Snapshots** and switched atomically on system rollback |
| `/home` | `/@home` | Personal files; snapshotted independently by **User Data** and preserved during ordinary system rollback |
| `/var/log` | `/@log` | Persistent logs kept outside `@root` rollback scope |
| `/.snapshots` | `/@snapshots` | Managed snapshot storage root |
| `/var/lib/containers` | `/@containers` | Container storage excluded from OS snapshots |
| `/var/lib/libvirt/images` | `/@libvirt` | Virtual-machine disk images excluded from OS snapshots |

Managed snapshot payloads and metadata live under `/.snapshots/anduinos-btrfs-snapshots-manager/`:

- `/.snapshots/anduinos-btrfs-snapshots-manager/deployments/` — immutable `@root` deployment snapshots.
- `/.snapshots/anduinos-btrfs-snapshots-manager/metadata/` — per-deployment JSON metadata records (`<uuid>.json`).
- `/.snapshots/anduinos-btrfs-snapshots-manager/transactions/` — active rollback transaction state and locks.
- `/.snapshots/anduinos-btrfs-snapshots-manager/personal/snapshots/` — immutable `@home` snapshots (`<uuid>/home`).
- `/.snapshots/anduinos-btrfs-snapshots-manager/personal/metadata/` — Personal Files snapshot JSON metadata.
- `/.snapshots/anduinos-btrfs-snapshots-manager/personal/browse-locks/` — active read-only browse lock files.

Never delete files directly inside `/.snapshots/anduinos-btrfs-snapshots-manager/` with `rm`; always use the GUI or CLI so metadata, protection flags, and Btrfs subvolumes stay consistent.

### On-disk file inventory

| Layer | Installed / generated paths | Purpose |
| --- | --- | --- |
| **User executables** | `/usr/bin/anduinos-btrfs-snapshots-manager`<br>`/usr/bin/anduinos-btrfs-snapshots-manager-cli` | GTK4/Libadwaita desktop application and command-line D-Bus client |
| **Privileged & internal helpers** | `/usr/libexec/anduinos-btrfs-snapshots-manager-helper`<br>`/usr/libexec/anduinos-btrfs-snapshots-manager-scheduler`<br>`/usr/libexec/anduinos-btrfs-snapshots-manager-notifier`<br>`/usr/libexec/anduinos-btrfs-snapshots-manager-apt-hook`<br>`/usr/libexec/anduinos-btrfs-snapshots-manager-initramfs`<br>`/usr/libexec/anduinos-btrfs-snapshots-manager-boot-config`<br>`/usr/libexec/anduinos-btrfs-snapshots-manager-confirm`<br>`/usr/libexec/anduinos-btrfs-snapshots-manager-provision-factory`<br>`/usr/libexec/anduinos-btrfs-snapshots-manager-offline` | D-Bus helper, scheduled retention worker, session notifier, APT hook, early-boot rollback engine, GRUB helper, boot confirmation, factory baseline provisioner, and offline rescue helper |
| **Configuration & state** | `/etc/anduinos-btrfs-snapshots-manager/automation.toml`<br>`/etc/anduinos-btrfs-snapshots-manager/apt-snapshots.toml`<br>`/usr/share/anduinos-btrfs-snapshots-manager/defaults/{automation,apt-snapshots}.toml`<br>`/var/lib/anduinos-btrfs-snapshots-manager/integrity-state.json`<br>`/usr/lib/tmpfiles.d/anduinos-btrfs-snapshots-manager.conf`<br>`/run/anduinos-btrfs-snapshots-manager/top` | Schedule/retention/free-space guard config, APT hook policy, shipped defaults, Btrfs scrub schedule/bandwidth state, tmpfiles config, and transient confirmation mount point |
| **Systemd system units & timers** | `/usr/lib/systemd/system/anduinos-btrfs-snapshots-manager-helper.service`<br>`/usr/lib/systemd/system/anduinos-btrfs-snapshots-manager-scheduler.{service,timer}`<br>`/usr/lib/systemd/system/anduinos-btrfs-snapshots-manager-scrub.{service,timer}`<br>`/usr/lib/systemd/system/anduinos-btrfs-snapshots-manager-confirm.service` | On-demand D-Bus helper, enabled-by-default snapshot scheduler and 30-day scrub timers, and post-rollback boot confirmation service |
| **Systemd user unit & autostart** | `/usr/lib/systemd/user/anduinos-btrfs-snapshots-manager-notifier.service`<br>`/etc/xdg/autostart/org.anduinos.BtrfsSnapshotsManager.Notifier.desktop` | Session notification relay for background pause, scrub, and rollback events |
| **D-Bus & Polkit** | `/usr/share/dbus-1/system.d/org.anduinos.BtrfsSnapshotsManager.conf`<br>`/usr/share/dbus-1/system-services/org.anduinos.BtrfsSnapshotsManager.service`<br>`/usr/share/dbus-1/services/org.anduinos.BtrfsSnapshotsManager.service`<br>`/usr/share/polkit-1/actions/org.anduinos.BtrfsSnapshotsManager.policy`<br>`/usr/share/polkit-1/rules.d/50-org.anduinos.BtrfsSnapshotsManager-root.rules`<br>`/usr/share/polkit-1/rules.d/51-org.anduinos.BtrfsSnapshotsManager-desktop.rules` | System/session D-Bus activation (`org.anduinos.BtrfsSnapshotsManager`) and Polkit authorization rules |
| **APT hook** | `/etc/apt/apt.conf.d/90-anduinos-btrfs-snapshots-manager` | Invokes `anduinos-btrfs-snapshots-manager-apt-hook` around DPKG package transactions |
| **Dracut initramfs module** | `/usr/lib/dracut/modules.d/91anduinos-btrfs-snapshots-manager/module-setup.sh`<br>`/usr/lib/dracut/modules.d/91anduinos-btrfs-snapshots-manager/anduinos-btrfs-snapshots-manager.sh` | Embeds the early-boot rollback hook into initramfs images |
| **GRUB & EFI boot state** | `/etc/grub.d/01_anduinos_btrfs_snapshots_manager_env`<br>`/etc/grub.d/41_anduinos_btrfs_snapshots_manager`<br>`/boot/efi/EFI/anduinos/btrfs-snapshots-manager-grubenv`<br>`/usr/libexec/anduinos-btrfs-snapshots-manager/no-os-prober/{os-prober,linux-boot-prober}` | Generates the one-shot recovery GRUB entry and stores one-time boot-next state on the EFI System Partition |
| **Files (Nautilus) integration** | `/usr/share/nautilus-python/extensions/anduinos_btrfs_snapshots_manager_file_history.py` | Zero-I/O context menu integration for `@home` and administrator `@root` history |
| **Protocol & schemas** | `/usr/share/anduinos-btrfs-snapshots-manager/recovery-protocol-version`<br>`/usr/share/anduinos-btrfs-snapshots-manager/{deployment-v1,rollback-v3,rollback-v4,rollback-v5,root-cleanup-v1,personal-snapshot-v1}.schema.json` | Recovery protocol version marker and JSON schemas for metadata and transactions |

### CLI management and troubleshooting

`anduinos-btrfs-snapshots-manager-cli` talks to the same `org.anduinos.BtrfsSnapshotsManager` D-Bus helper as the GUI (mutating and full-verification commands prompt for Polkit authentication):

```bash
# Inspect Btrfs layout readiness and any armed rollback transaction
anduinos-btrfs-snapshots-manager-cli status

# List, inspect, verify, preview, or arm a system (@root) snapshot
anduinos-btrfs-snapshots-manager-cli list
anduinos-btrfs-snapshots-manager-cli show <deployment-uuid>
anduinos-btrfs-snapshots-manager-cli verify <deployment-uuid>
anduinos-btrfs-snapshots-manager-cli preview <deployment-uuid>
anduinos-btrfs-snapshots-manager-cli restore <deployment-uuid>

# Cancel an armed rollback before rebooting
anduinos-btrfs-snapshots-manager-cli cancel-restore

# Create, list, browse, or delete Personal Files (@home) snapshots
anduinos-btrfs-snapshots-manager-cli personal-list
anduinos-btrfs-snapshots-manager-cli personal-create "Before cleanup"
anduinos-btrfs-snapshots-manager-cli personal-files <uuid> Documents
anduinos-btrfs-snapshots-manager-cli personal-delete <uuid>
```

Pass `--json` to `status`, `create`, `list`, `show`, `verify`, `preview`, `personal-create`, `personal-list`, or `personal-files` for script-friendly output (for `create` and `personal-create`, place `--json` before `<title>`).

To diagnose layout, timer, or helper issues directly from a terminal:

```bash
# Confirm all six expected Btrfs subvolumes are mounted
findmnt -t btrfs -o TARGET,SOURCE,FSTYPE,OPTIONS

# Check timer schedules and recent helper/scheduler/scrub/confirmation logs
systemctl list-timers 'anduinos-btrfs-snapshots-manager*'
journalctl -u anduinos-btrfs-snapshots-manager-helper.service \
           -u anduinos-btrfs-snapshots-manager-scheduler.service \
           -u anduinos-btrfs-snapshots-manager-scrub.service \
           -u anduinos-btrfs-snapshots-manager-confirm.service -n 100
```

### Safe disabling and removal

- **Pause automation without uninstalling:** Disable scheduled snapshots or package-change hooks in **Auto Snapshot Settings** (or edit `/etc/anduinos-btrfs-snapshots-manager/automation.toml` and `/etc/anduinos-btrfs-snapshots-manager/apt-snapshots.toml`).
- **Uninstall cleanly:** Ensure no rollback is currently armed (`anduinos-btrfs-snapshots-manager-cli cancel-restore`), then remove or purge the package:

```bash
sudo apt remove anduinos-btrfs-snapshots-manager
# Or remove package-owned configuration and state files as well:
sudo apt purge anduinos-btrfs-snapshots-manager
```

During removal, the package maintainer scripts automatically disable and stop the manager's systemd timers and services, rebuild initramfs (`update-initramfs -u`), and regenerate the GRUB menu without the one-shot recovery entry. `apt purge` additionally removes `/etc/anduinos-btrfs-snapshots-manager/{automation,apt-snapshots}.toml`, `/var/lib/anduinos-btrfs-snapshots-manager/integrity-state.json`, and `/boot/efi/EFI/anduinos/btrfs-snapshots-manager-grubenv`. Existing Btrfs subvolumes under `/.snapshots/anduinos-btrfs-snapshots-manager/` are intentionally preserved on purge so historical recovery points are never deleted silently; if you no longer need them after removing the package, delete them explicitly with `sudo btrfs subvolume delete`.

See [Backup and Restore](../../../Install/Backup-And-Restore.md) for an independent backup strategy, and [Btrfs snapshots: a practical walkthrough](../../../Skills/System-Management/Btrfs-Backup-and-Recovery.md) for a step-by-step hands-on exercise.
