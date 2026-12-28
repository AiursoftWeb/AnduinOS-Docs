# Microsoft OneDrive

Microsoft does not provide an official desktop OneDrive client for Linux. Do not try to run `OneDriveSetup.exe` with Wine or Bottles — native Linux integrations work much more reliably.

On AnduinOS, choose the option that matches how you use OneDrive:

| Option | Best for | Sync model | Cost |
| --- | --- | --- | --- |
| **GNOME Online Accounts** (Built-in) | Everyday file access with zero setup | On-demand network mount (online only) | Free |
| **[abraunegg/onedrive](https://github.com/abraunegg/onedrive) + [OneDriveGUI](https://github.com/bpozdena/OneDriveGUI)** | Offline access and full local folder sync | Continuous two-way local sync | Free / Open Source |
| **[Insync](https://www.insynchq.com/)** | Windows-like desktop GUI and selective sync | Continuous two-way local sync | Paid (one-time license) |
| **[OneDrive Web](https://onedrive.live.com/)** | Occasional uploads and downloads | Browser-based | Free |
| **[rclone](https://rclone.org/)** | Power users, scripts, and multi-cloud mounts | Scripted sync or FUSE mount | Free / Open Source |

## Built-in GNOME Online Accounts (Recommended for most users)

AnduinOS preinstalls `gnome-online-accounts`, `gvfs-backends`, and `gvfs-fuse`, so you can mount OneDrive directly inside **Files** without installing third-party software.

1. Open **Settings → Online Accounts**.
2. Select **Microsoft 365**.
3. Click **Sign In** and log in with your Microsoft account.
   - For personal accounts (`@outlook.com`, `@hotmail.com`, etc.), leave the optional Client ID and Tenant ID fields blank.
4. Ensure the **Files** toggle is enabled.

Your OneDrive storage will appear in the sidebar of **Files**. Files are fetched on demand and do not consume local disk space.

!!! note "Online-only access"

    GNOME Online Accounts mounts OneDrive as a remote GVfs location rather than syncing a local copy. Files require an internet connection to open. Some work or school Microsoft 365 organizations also restrict third-party OAuth logins and may require administrator approval.

## Two-way local sync (Free & Open Source): `abraunegg/onedrive` + `OneDriveGUI`

If you need a local folder that stays synchronized offline and supports OneDrive Personal, OneDrive for Business, and SharePoint libraries, use the community [OneDrive Client for Linux (`abraunegg/onedrive`)](https://github.com/abraunegg/onedrive).

1. **Install the `onedrive` sync engine**: Follow the upstream [Ubuntu/Debian installation instructions](https://github.com/abraunegg/onedrive/blob/master/docs/ubuntu-package-install.md) to install the latest release from the OpenSUSE Build Service (OBS) repository.

   !!! warning "Avoid the default distribution package"

       The upstream maintainer advises against installing `onedrive` directly from Ubuntu's default `universe` repository because it lags behind upstream fixes. Also note that `/etc/os-release` on AnduinOS sets `ID=anduinos`; when following Ubuntu repository instructions, match your system's `UBUNTU_CODENAME` (for example, Ubuntu 26.04 `resolute` on AnduinOS 2.0 LTS). See [Differences from Ubuntu](../../../Differences-From-Ubuntu.md#1-system-identity-and-minimal-upstream-override-footprint) for details.

2. **Optional graphical interface (`OneDriveGUI`)**: If you prefer a visual setup wizard, multi-account management, and a system tray status icon instead of the CLI, download the official AppImage from [OneDriveGUI on GitHub](https://github.com/bpozdena/OneDriveGUI/releases).

## Commercial desktop client: Insync

If you rely heavily on OneDrive and want a polished commercial client with a `.deb` installer, selective sync, and visual conflict resolution, [Insync](https://www.insynchq.com/) offers a one-time license (not a recurring subscription) and supports OneDrive alongside Google Drive and Dropbox.

## Web access and `rclone`

- **Web access**: For occasional use with zero configuration, open [OneDrive on the web](https://onedrive.live.com/) in your browser.
- **Command-line / scripted workflows**: Install [rclone](https://rclone.org/) to sync or mount OneDrive alongside other cloud providers:

```bash
sudo apt update
sudo apt install rclone
rclone config
```

!!! note "Retired clients"

    **Celeste**, which was previously available on Flathub as a GUI wrapper for `rclone`, has reached end-of-life and been archived. Use one of the actively maintained options above instead.
