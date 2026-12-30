# AnduinOS Pro

**AnduinOS 2 Pro** adds extra protection, offline update capabilities, curated wallpapers, and one year of official support on top of the standard **AnduinOS 2** desktop.

Standard **AnduinOS 2** remains free, open-source software (GPLv3) with the full desktop environment, built-in applications, ordinary security and software updates, Btrfs snapshots, factory reset, online scrub, and Secure Boot. Both **AnduinOS 2** and **AnduinOS 2 Pro** use the **exact same ISO image**—you do not need a separate download or an account to install AnduinOS.

[Explore AnduinOS Pro](https://www.anduinos.com/pro){ .md-button .md-button--primary }
[Buy AnduinOS Pro](https://licenses.anduinos.com/Buy){ .md-button }
[Licensing Center](https://licenses.anduinos.com/){ .md-button }

## What AnduinOS 2 Pro Includes

### 1. Disk Encryption (LUKS2)

Full-disk encryption keeps your files unreadable without your key—even if a powered-off laptop is lost or someone physically removes the storage drive.

- Covers system files, personal files, and disk swap on supported installations.
- Unlocks with your disk passphrase or emergency recovery key ([why AnduinOS does not offer passwordless automatic decryption](Skills/System-Management/Why-No-Automatic-Disk-Decryption.md)).

!!! note "Encryption is not a backup"
    Disk encryption protects data at rest when your machine is powered off. Store your emergency recovery key separately and keep independent backups of important data.

### 2. Independent Recovery Environment

When a bad driver or broken update prevents your main desktop from reaching the login screen, AnduinOS 2 Pro can boot into an independent recovery environment to restore the system to working order while keeping your personal files in place.

- **Dedicated `AOS_RECOVERY` partition**: Boots a minimal independent kernel and native LVGL framebuffer/DRM graphical interface (English UI with text fallback) from a dedicated `AOS_RECOVERY` ext4 volume (`>= 256 MiB`)—no GNOME, Wayland, or USB stick required.
- **OpenPGP boot verification (UEFI)**: Both the installed GRUB recovery entry and the MOK-signed fallback menu verify the detached OpenPGP signature (`SHA256SUMS.sig`) and SHA-256 digests of the recovery kernel (`vmlinuz`) and initramfs (`initrd.img`) before booting. Any tampered manifest, signature, kernel, or initramfs is rejected.
- **Explicit safety snapshot & LUKS2 unlock**: Prompts you to run **Snapshot Current State** before rolling back, and unlocks the installer's single LUKS2 encrypted root using your disk password or emergency recovery key. The public `AOS_RECOVERY` partition never stores your machine unlock credential.
- **Scope**: Supports plain partitions or the installer's single LUKS2 partition (LVM and RAID layouts are not supported). Recovery requires a supported installation, readable storage, and a usable snapshot.

### 3. Offline Update Packages

AnduinOS 2 Pro provides access to official offline update packages so you can keep computers up to date without a live internet connection.

- Access to official offline update packages continues throughout the official support lifecycle of the corresponding AnduinOS 2.x LTS release.

### 4. Extra Wallpapers

Includes an extra curated collection of high-resolution wallpapers (`anduinos-wallpapers-pro`) that can be installed directly from **About AnduinOS**.

!!! note "Wallpaper licensing"
    While AnduinOS packaging scripts remain GPLv3, the bundled Pro wallpaper images are provided for personal desktop wallpaper use only and are not licensed under the GNU GPL for third-party commercial redistribution. Full per-file attribution is included in `/usr/share/doc/anduinos-wallpapers-pro/copyright`.

### 5. One Year of Official Support

Get direct help with installing, activating, updating, and using official, unmodified AnduinOS from the AIURSOFT team.

- **Device coverage**: Covers one individual user on up to **7 active devices** under one AIURSOFT account. You can view and manage active devices anytime at [licenses.anduinos.com/MyLicenses](https://licenses.anduinos.com/MyLicenses).
- **Ticket quotas**: Submit tickets through the official support portal at [licenses.anduinos.com/MySupport](https://licenses.anduinos.com/MySupport) (follow-up may also take place by email or Discord). Each active support year includes:
  - Up to **4 Urgent tickets** (24/7 coverage, 25-minute initial response target)
  - Up to **25 Standard tickets** (24-hour initial response target)
- **Extensions**: Purchasing again under the same AIURSOFT account automatically extends your official support period by one additional year (without stacking same-year ticket quotas).
- **Scope**: Official support covers official, unmodified AnduinOS packaging and does not guarantee resolving every issue, adding new features, or covering third-party software outside official AnduinOS packaging.

## Free vs. Pro Comparison

Standard **AnduinOS 2** is free and open source forever (GPLv3); **AnduinOS 2 Pro** is an optional add-on tier (currently free to try for 30 days via the [Public Preview](#30-day-pro-public-preview)). Both editions share the same free ISO image and core open-source desktop experience:

| Feature | AnduinOS 2 | AnduinOS 2 Pro |
| --- | :---: | :---: |
| Desktop, built-in apps, and ordinary updates | ✓ | ✓ |
| Btrfs snapshots, factory reset, and 30-day online scrub | ✓ | ✓ |
| Secure Boot (on supported installations) | ✓ | ✓ |
| Freedom to modify your system | ✓ | ✓ |
| Independent Recovery Environment | — | ✓ |
| Disk encryption (LUKS2) | — | ✓ |
| Offline update packages | — | ✓ |
| Extra wallpapers (`anduinos-wallpapers-pro`) | — | ✓ |
| Official support | — | ✓ (1 year, up to 7 devices) |

## Pricing, Licensing, and Refunds

- **One-time purchase (not a subscription)**: **US$29** plus applicable VAT, GST, or sales tax calculated at checkout by Paddle.
- **Release coverage**: Covers the **AnduinOS 2.x** release series (such as 2.0, 2.1, and subsequent 2.x updates) with permanent offline local Pro features, continued access to official offline update packages throughout the corresponding 2.x LTS lifecycle, and one year of official support. Future major generations (such as AnduinOS 3 Pro) may be sold separately.
- **Same ISO download**: Download AnduinOS 2 from [www.anduinos.com](https://www.anduinos.com/) without paying or signing in, then choose your edition during installation or activate Pro later inside **About AnduinOS**.
- **Refunds**: Website purchases completed through Paddle follow Paddle's Refund Policy, Paddle's Buyer Terms, and applicable consumer law (see the [Refund Policy](https://www.anduinos.com/refund.html) and [Terms of Service](https://www.anduinos.com/terms.html#11-anduinos-pro-purchases-and-official-support)). Revoking Pro entitlements after a refund will **never** lock you out of your locally encrypted files.

## 30-Day Pro Public Preview

You can try **AnduinOS 2 Pro** for **30 days** before purchase—with **no account** and **no payment** required.

1. Visit [www.anduinos.com/pro](https://www.anduinos.com/pro) to confirm the current Public Preview status and preview activation code (during the current Public Preview window, the code is `11111-11111-11111-11111`).
2. Enter the preview code **online** either:
   - **During a fresh AnduinOS 2 installation**, or
   - Inside **About AnduinOS** on an updated AnduinOS 2 system.
3. Each device receives one **30-day** preview window.
4. **Upgrading to a permanent license anytime**: While a preview or time-limited activation code is active, open **About AnduinOS** (`aosver`) and click **Change Code…** on the license card (or run `anduinos-license activate <YOUR-CODE>` in a terminal) to switch directly to your purchased permanent activation code without waiting for the 30-day preview to expire. Your existing license in `/etc/anduinos/license-signed.json` stays untouched until the new code is verified online and atomically replaced, and **Change Code…** automatically hides once a permanent license is active.

!!! info "Public Preview terms and expiration"
    - New Public Preview activations are open until **February 1, 2027**; any device activated before that date still receives its full 30 days.
    - Public Preview does **not** include official support tickets. For feedback and community help, visit [AnduinOS GitHub Discussions](https://github.com/Anduin2017/AnduinOS/discussions).
    - After 30 days, your system returns to standard AnduinOS 2 while **keeping** any disk encryption, Recovery Environment, and wallpapers you already installed.
