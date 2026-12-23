# AnduinOS Control Panel

Control Panel brings system settings, AnduinOS tools, and recovery options into one searchable split-view window. Open **Control Panel** from the application menu, browse the eight categories from the left sidebar or the **Control Panel Home** grid, switch between **Category** and **Large Icons** views, or filter instantly using the sidebar search bar. Some entries open another application; others, including **Software Source**, **Startup and Boot**, and **Wireless Region**, open a settings window inside Control Panel.

![Control Panel Home with eight organized categories, top system overview bar, and sidebar navigation](images/control-panel.png)

## Software sources and updates

Under **Programs**, select **Software Source**, the first entry in that category. The window has **Automatic**, **Advanced**, and **Flatpak** tabs. Automatic shows the current Ubuntu mirror and provides two actions:

- **Switch to Fastest Mirror** tests available mirrors and asks before applying a different one. Applying a mirror requires administrator authorization and refreshes package indexes. If the refresh fails, the helper restores the original source and retries the refresh.
- **Check for Updates** refreshes package information and checks for available APT package upgrades. When updates are available, select **Install Updates** to install them.

![Software Source window showing the current mirror, Switch to Fastest Mirror, and Check for Updates](images/software-source.png)

**Advanced** lets you select an Ubuntu mirror or enter a custom address. Starting with 2.0.5, **Flatpak** shows the current system-wide Flathub address and provides a dropdown for **Official Flathub** or **USTC (China)**, followed by **Apply**. Applying a choice asks for administrator authorization and switches the system Flathub remote. A current custom address is shown as it is and requires an explicit choice before replacement. If Flathub is missing, it is added through the official repository descriptor before applying the selected source.

Expand **Terminal Output** to inspect progress and errors. Switching a mirror does not itself install package upgrades. Flatpak application updates are managed separately through App Store.

You can test mirrors after moving or changing networks. See [Select best APT source](../../../Install/Select-Best-Apt-Source.md) and [Update your system](../../../Install/Update-Your-System.md).

## Find a setting

Use these entries to configure the corresponding feature:

| Setting | Where to find it |
| --- | --- |
| APT mirrors, Flathub source, and system package updates | Programs → Software Source |
| Default operating system, boot menu wait time, and GRUB display mode | System and Security → Startup and Boot |
| Desktop memory protection and foreground application priority | System and Security → Virtual Memory Settings, then its **Memory Protection** tab |
| On-device local AI (`Why AI`) | AI Stack → On-device AI |
| Bash command suggestions | AI Stack → Bash Command Predictions |
| Offline voice input | AI Stack → Voice Typing |
| Local Network Discovery (mDNS) | Network and Internet → Firewall, then its mDNS setting |
| Wi-Fi regulatory domain (5 GHz / 6 GHz channels) | Network and Internet → Wireless Region |
| Gaming readiness, Steam/Bottles/ProtonUp-Qt, GameMode, and Intel split-lock tuning | Hardware and Drivers → Gaming |
| Automatic Btrfs snapshots | Backup and Recovery → System Snapshots, then **Auto Snapshot Settings** |
| Independent Home backups | Backup and Recovery → Back Up Home Folder |
| Online accounts | GNOME Settings → Online Accounts |

Open **Startup and Boot** in Control Panel to pick the default operating system, set **Boot menu wait time** (**Automatic**, **0–30 seconds**, or **Wait indefinitely**), check effective timeout and boot-failure detection under **System information**, or adjust menu display (**High resolution**, **Automatic**, **Large text mode**, or **Text console (compatibility)**). On encrypted UEFI installations, switching **Boot display** between **Text console (compatibility)** and graphical modes also synchronizes the pre-boot disk unlock interface. See [GRUB boot menu settings](../../../Skills/System-Management/GRUB-Boot-Menu.md) and [GRUB Display Modes](../../../Skills/System-Management/GRUB-Display-Modes.md).

## Wireless Region

Open **Network and Internet → Wireless Region** in Control Panel (or search for **Wireless Region**) to inspect and manage the Linux kernel's Wi-Fi regulatory domain (`iw reg get`).

- **Automatic from time zone (default):** When `anduinos-network-tweaks` is installed, AnduinOS maps your system time zone (`/etc/localtime`) to an ISO 3166-1 country code on wireless adapter detection (`udev`) and whenever the time zone changes (`iw-set-regdomain.path`). Wired-only systems, virtual machines without Wi-Fi hardware, and non-geographic time zones such as `Etc/UTC` are skipped cleanly without errors.
- **Manual country override:** If your physical location differs from your system time zone (for example, while traveling or keeping a home time zone), turn off **Set automatically from time zone**, select your current country or region, and select **Apply**. This writes `COUNTRY=<CODE>` to `/etc/iw-regdomain` through PolicyKit and applies the change immediately without restarting. Turn automatic mode back on and apply to remove the override.
- **Firmware-managed adapters:** Some modern Wi-Fi adapters (such as Intel `iwlwifi` with Location Aware Regulatory, shown as `phy#0 (self-managed)` in `iw reg get`) determine their regulatory domain in firmware or from nearby access points. Control Panel detects these adapters and displays a notice: changing the setting updates the system global domain, while the adapter may continue enforcing its hardware-detected region.
- **Independent package:** `anduinos-network-tweaks` is recommended rather than required by the desktop metapackage. You can remove it independently with `sudo apt remove anduinos-network-tweaks` without affecting Control Panel or desktop settings. On systems upgraded from earlier releases via `apt upgrade` (where newly added `Recommends` packages are not installed automatically), **Wireless Region** displays an inline **Install** banner so you can enable it in one click.

For the full list of installed/generated files, CLI diagnostics (`iw reg get`, `systemctl`, `journalctl`), manual `/etc/iw-regdomain` administration, and clean removal verification, see [Wi-Fi Regulatory Domain](../../../Skills/System-Management/Wi-Fi-Regulatory-Domain.md).

## Gaming

Open **Hardware and Drivers → Gaming** in Control Panel (or search for **Gaming** or **GameMode**) to inspect gaming readiness, install optional sandboxed gaming tools, and configure Game Mode.

The window is organized into two tabs:

- **Readiness & Tools:** Displays a live readiness overview covering graphics and hybrid GPU switching (linking directly to Driver Center when needed), universal controller permissions (`steam-devices`, with one-click reinstall if removed), optional Xbox wireless controller support (`xpadneo`), and kernel features (`/dev/ntsync` and `vm.max_map_count`). Below the readiness checks, **Platforms & Tools** provides one-click Flathub installation and launch buttons for **Steam**, **Bottles**, and **ProtonUp-Qt**. Because these Flatpak applications bundle their own 32-bit Vulkan and GPU drivers, enabling host `i386` multiarch packages is not required.
- **Game Mode:** Manages **Feral GameMode** (preinstalled on AnduinOS 2.1+ with automatic `gamemode` group setup during installation; optional one-click install on AnduinOS 2.0 via `--no-install-recommends` with zero `i386` packages) and lets you toggle **Disable Intel split-lock throttling** (`kernel.split_lock_mitigate=0`).

### Managed files and CLI control

- **Split-lock drop-in:** Turning **Disable Intel split-lock throttling** on writes `/etc/sysctl.d/80-anduinos-gaming.conf` (`kernel.split_lock_mitigate = 0`, mode `0644`) via the restricted PolicyKit helper `/usr/libexec/anduinos-control-panel/gaming-helper` (`com.anduinos.ControlPanel.manage-gaming`) and applies it immediately via `sysctl -w`. Turning it off removes `/etc/sysctl.d/80-anduinos-gaming.conf` and restores `kernel.split_lock_mitigate = 1`. On ARM64 or kernels without `/proc/sys/kernel/split_lock_mitigate`, the switch is marked unavailable automatically.
- **GameMode permissions:** Fresh AnduinOS 2.1 installations configure `gamemode` group membership automatically during setup so GameMode is ready on first boot. On AnduinOS 2.0 (after installing GameMode on demand) or existing 2.1 systems that received `gamemode` through an APT upgrade, click **Grant Permissions** in **Game Mode** and sign out and back in once (no reboot needed) so your session picks up CPU governor and `nice` permissions. Flatpak Steam connects automatically through the `org.freedesktop.portal.GameMode` portal; other games can invoke `gamemoderun %command%`. Inspect live status anytime with `gamemoded -s`, or remove it cleanly via Control Panel or `sudo apt remove gamemode gamemode-daemon`.

See [Steam](../../Games/Steam/Steam.md) for Steam and Proton setup details.

## On-device AI

AnduinOS 2 groups its private, local AI features under **AI Stack** in Control Panel—all running on your own hardware without cloud accounts or background daemons:

- **On-device AI (`Why AI`)**: Open **AI Stack → On-device AI** (or search for **On-device AI**) to toggle the local [Why AI](../../Development/Why-AI/Why-AI.md) assistant (`anduinos-why-ai`), powered by `llama.cpp` with a bundled Google Gemma 4 E2B model. Turning it on downloads and installs the package automatically (this can take several minutes depending on your connection); once installed, run `why` in Terminal or start a local OpenAI-compatible server with `why -s`.
- **Bash Command Predictions**: Open **AI Stack → Bash Command Predictions** to configure local terminal command suggestions. See [Bash Command Suggestions](../Bash-Command-Suggestions/Bash-Command-Suggestions.md).
- **Voice Typing**: Open **AI Stack → Voice Typing** to install and configure offline speech-to-text, described below.

## Voice Typing

Voice Typing is an optional, local speech-to-text feature for AnduinOS 2. Open **AI Stack → Voice Typing** in Control Panel, or search for **Voice Typing**.

1. Select **Install Voice Typing**, review the model download information, and authorize installation with your password. An internet connection is needed to download the packages and model; recognition runs locally after installation.
2. Wait for installation to finish, then **sign out and sign back in once** to activate the desktop integration.
3. Focus a text field and press **Super + H** (the Windows key plus H). Wait for **Listening** before speaking. Press the shortcut again to stop.

### First-start performance test

With automatic backend selection, the first start without a usable saved result runs a short performance test to choose a CPU or GPU configuration. It uses bundled audio with the microphone off and a 10-second measurement budget. Model preparation follows, so the countdown is not a promise that the whole startup finishes in 10 seconds.

Starting with the 2.0.5 updates, the saved selection is reused across subsequent starts, sign-outs, reboots, package updates, and changes to the recognition model, language, or thread settings. It does not expire on a timer. If the first measurement cannot find a working candidate, the CPU fallback selection is also saved, avoiding another test at every start.

The cache belongs to your user account and is normally stored at `~/.cache/anduinos-whisper/performance.json`. If `XDG_CACHE_HOME` is set, it is stored at `$XDG_CACHE_HOME/anduinos-whisper/performance.json` instead. Deleting the file, a cache-cleaning tool removing it, or an unreadable or invalid saved result can cause automatic selection to test again. Keep this file if you want to retain the selection.

### Measure again when needed

In Voice Typing settings, select **Retest** to request a longer performance test the next time listening starts. **Restore defaults** in the performance settings also requests a retest and restores automatic backend and thread selection. These are explicit actions; ordinary use does not require them.

Automatic live transcription has a separate check for current performance evidence. After a model or configuration change, it may stop showing words while you speak even though the saved backend is still reused. Final recognition continues; this does not itself trigger another performance test.

If **Super + H** does nothing immediately after installation, finish the sign-out/sign-in step first. If the microphone is not working once listening starts, follow [Sound and Microphones](../../../Install/Troubleshoot-Sound.md).

## Backup and recovery

**System Snapshots** opens [Disk Snapshots Manager](../Disk-Snapshots-Manager/Disk-Snapshots-Manager.md) for supported Btrfs installations. The manager owns snapshot creation, automatic schedules, retention, and recovery checks.

**Factory Reset** opens the manager's reset workflow. It requires a supported Btrfs layout and the installer-created **New OS** baseline. The default preserves Home. The optional **Roll back user data** choice also resets Home and preserves its snapshot history. Read the [factory reset guide](../Disk-Snapshots-Manager/Disk-Snapshots-Manager.md#factory-reset) before confirming.

**Back Up Home Folder** opens the backup application or offers to install it. Keep independent backups even when local snapshots are enabled; both live files and same-disk snapshots can be lost with the disk. See [Backup and Restore](../../../Install/Backup-And-Restore.md).
