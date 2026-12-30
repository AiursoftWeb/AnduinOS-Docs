# Backup and Restore

For a hands-on first checkpoint and file-recovery exercise, follow [Btrfs snapshots: a practical walkthrough](../Skills/System-Management/Btrfs-Backup-and-Recovery.md).

It is crucial to back up your data regularly to prevent data loss. AnduinOS supports both modern graphical tools for effortless backups and powerful command-line utilities for advanced users.

## Local recovery with Disk Snapshots Manager

New AnduinOS installations using Btrfs include **Disk Snapshots Manager**. It can roll the operating system back after a broken update and recover earlier versions of files from independent Personal Files snapshots.

![System snapshots in Disk Snapshots Manager](../Applications/System/Disk-Snapshots-Manager/images/system-recovery.png)

Open **Control Panel → Backup and Recovery → System Snapshots**. See the complete [Disk Snapshots Manager guide](../Applications/System/Disk-Snapshots-Manager/Disk-Snapshots-Manager.md) for system rollback, Personal Files history, automatic snapshots, retention, and disk-health checks. Scheduled snapshots pause below the configured free-space minimum, which defaults to **40 GiB**; the initial factory recovery points are not subject to that additional limit.

### Return to the initial installed state

Control Panel offers **Backup and Recovery → Factory Reset** on supported Btrfs installations with an installer-created **New OS** recovery point. It preserves Home by default. Choosing **Roll back user data** restores the initial Home baseline and preserves Home snapshot history; it affects the shared Home subvolume, not just the currently signed-in user. Back up files you want to keep to another device or service first. See the [factory reset procedure and prerequisites](../Applications/System/Disk-Snapshots-Manager/Disk-Snapshots-Manager.md#factory-reset).

!!! warning "A local snapshot is not an independent backup"

    Btrfs snapshots normally share the same physical disk as the current system. If that disk fails or the computer is lost, both the live files and snapshots may disappear. Use the methods below to keep another copy on external storage or a remote service.

## Independent graphical backups

Use an external disk or remote service for protection that survives failure of the system drive.

### 1. Cloud Sync via Online Accounts

You can seamlessly sync your files, contacts, and calendar with cloud providers without installing extra software.

1. Open **Settings** -> **Online Accounts**.
2. Select your provider (Google, Microsoft, or Nextcloud) and sign in.
3. Your cloud storage will automatically appear in the File Manager, allowing you to drag and drop files directly.

### 2. Automated Backups with Deja Dup

For comprehensive backups (including automatic scheduling and encryption), we recommend **Deja Dup**.

![Deja Dup Backups](images/deja-dup-backups.png)

1. Open **Control Panel → Backup and Recovery → Back Up Home Folder**, or open **Software** and search for `Deja Dup`.
2. Install and launch the **Backups** app.
3. Follow the setup wizard to:
   - Select which folders to back up (defaults to your Home folder).
   - Choose a destination (an external USB drive, Google Drive, or a network location).
   - Enable automatic scheduling so backups happen silently in the background.

### 3. Export and Import Desktop Settings (AnduinOS Appearance)

If you want to back up or migrate your GNOME desktop settings (wallpapers, themes, taskbar layout, extensions, and app preferences) without using the terminal:

1. Open **AnduinOS Appearance** from the application menu.
2. Go to **Backup & Advanced** → **Backup and Restore**.
3. Click **Export…** next to **Export GNOME settings** to save a dconf INI file anywhere you choose (for example, your Home folder or a USB drive).
4. To restore later, click **Import…** next to **Import GNOME settings**, select your saved file, and choose **Merge Import** or **Strict Restore** (if an import fails, AnduinOS Appearance automatically rolls back to your previous settings).

---

## Command Line (For Power Users)

If you prefer terminal-based workflows, you can use built-in Linux commands to manually manage backups.

### Locate the backup device

Before backing up your data, you should add an external backup device. This can be an external hard drive, a USB flash drive, or a network-attached storage (NAS) device. 

If you attached a new USB flash drive to your computer, you can find the device name by running:

```bash
sudo fdisk -l
```

The device name will be something like `/dev/sdb1`. You can use this device name to mount the USB flash drive. For example, to mount the USB flash drive to the `/mnt/backup` directory:

```bash
sudo mkdir -p /mnt/backup
sudo mount /dev/sdb1 /mnt/backup
```

You can verify that the USB flash drive is mounted by running:

```bash
cd /mnt/backup
df . -Th
```

### Backup home directory

To backup your home directory, you can use the `rsync` command. The following command will sync your home directory to the backup directory:

```bash
sudo rsync -Aavx --update --delete /home/$USER /mnt/backup
```

This command is cumulative, and incremental. You can run this command multiple times, and it will only copy the changes since the last run.

To restore your home directory from the backup, you can run with reverse source and destination:

```bash
sudo rsync -Aavx --update --delete /mnt/backup/$USER /home
```

### Backup dconf

`dconf` is a low-level configuration system that is used by the GNOME desktop environment. It contains data including wallpapers, themes, extensions, and application settings.

If you prefer a graphical interface, use **AnduinOS Appearance → Backup & Advanced → Backup and Restore** as described above. From the terminal, you can export and import settings to any existing directory and filename you like (for example, your home directory `~/` or a mounted `/mnt/backup` drive):

To export (backup) your dconf settings:

```bash
dconf dump / > ~/dconf-settings
```

To import (restore) your dconf settings from that file:

```bash
dconf load / < ~/dconf-settings
```

!!! note "Common `dconf` syntax pitfalls"
    - **Target directory must already exist**: If you write to a custom path such as `/mnt/backup/dconf-settings`, make sure `/mnt/backup` exists and is mounted first—otherwise the shell returns `No such file or directory`.
    - **Keep the `>` and `<` redirection operators**: `dconf dump` and `dconf load` take **only one argument** (`/`). Omitting `>` or `<` (or leaving an unquoted space in the file path) causes `error: too many arguments`.

### Backup /etc directory

The `/etc` directory contains system-wide configuration files. To backup the `/etc` directory, you can use the `tar` command:

```bash
sudo tar -czvf /mnt/backup/etc-backup.tar.gz /etc
```

To restore the `/etc` directory from the backup:

```bash
sudo tar -xzvf /mnt/backup/etc-backup.tar.gz -C /
```

### Automate backup

You can automate the backup process by creating a cron job. For example, to backup your home directory every day at 2:00 AM, you can run:

```bash title="Setup automatic backup at 2:00 AM"
sudo tee /usr/local/bin/backup.sh > /dev/null <<EOF
#!/usr/bin/env bash
set -euo pipefail
DEVICE=/dev/sda1
TARGET_USER="$USER"
if [ -e "\$DEVICE" ]; then
    mkdir -p /mnt/backup
    mount "\$DEVICE" /mnt/backup
    trap 'umount /mnt/backup 2>/dev/null || true' EXIT
    rsync -Aavx --delete --update "/home/\$TARGET_USER" /mnt/backup/
else
    echo "No \$DEVICE, skipping backup..."
    DATE=\$(date +'%Y-%m-%d-%H-%M-%S')
    echo "On \$DATE, no \$DEVICE, backup failed" >> /etc/motd
    exit 1
fi
EOF
sudo chmod +x /usr/local/bin/backup.sh
echo "0 2 * * * root /usr/local/bin/backup.sh" | sudo tee /etc/cron.d/home-backup > /dev/null
sudo chmod 0644 /etc/cron.d/home-backup
```
