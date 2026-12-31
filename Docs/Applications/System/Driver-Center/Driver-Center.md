# Driver Center

Driver Center is the central GTK4/Libadwaita application for checking and maintaining hardware support in AnduinOS 2. It organizes its navigation sidebar into three clear groups:

* **Overview:** **Home** (system health dashboard) and **About This Computer** (shareable hardware overview).
* **Hardware & Drivers:** detected GPUs (**Graphics** / **Intel Graphics**), additional `ubuntu-drivers` hardware (such as Intel IPU6/IPU7/USBIO/Vision MIPI cameras, Broadcom/Realtek Wi-Fi or Ethernet adapters, VMware/VirtualBox guest drivers, and DMI system OEM packages), **Audio**, **Printing Support**, **Xbox Controller**, and (when fingerprint hardware is present) **Fingerprint Reader**.
* **Firmware & Security:** **Device Firmware** (`fwupd`), **Secure Boot**, and—on activated AnduinOS 2 Pro installations—**Disk Encryption** and **Recovery Environment**.

Open the application menu, search for **Driver Center**, and launch it.

![Driver Center home page](images/driver-center-home.png)

## System Health Spotlight

The top card on **Home** highlights the single highest-priority actionable issue so you immediately know what to do next, with clickable shortcut chips underneath if additional items also need attention:

1. **Blockers and pending restarts:** driver scan errors or pending restarts after graphics or firmware updates.
2. **Hardware and trust faults:** missing/broken NVIDIA or GPU kernel modules, Secure Boot trust/MOK/DKMS/bootloader issues, audio or CUPS service/package faults, broken installed Xbox drivers, `fwupd` errors, or (on Pro) Recovery Environment faults.
3. **Recommended installs and updates:** missing or upgradable recommended GPU drivers, incomplete Intel acceleration packages, or available LVFS firmware updates.

When no actionable issue remains, the card turns emerald green (**All Systems Ready**). Optional choices never block the all-green state: plaintext (unencrypted) disks, Community-edition Pro cards, UEFI Secure Boot intentionally disabled in firmware when MOK trust is healthy, paused print queues, and uninstalled optional Xbox drivers are never treated as faults.

Most checks are read-only and do not require administrator access. Driver Center asks for authentication only when an operation needs to install a package, change a service, repair driver signing, read optional SMBIOS memory module specs, or update firmware.

## About This Computer

Under **Overview**, **About This Computer** presents a privacy-safe, screenshot-friendly summary of your CPU, usable memory, GPU, system disk, connected displays, motherboard, and estimated system installation date (omitting hostnames, usernames, IP/MAC addresses, and serial numbers). Expanding **Show detailed specifications** adds full storage volumes, PCI device drivers, desktop/session info, package counts (`dpkg` and Flatpak), live usage snapshots, and an optional **Read memory specifications** button backed by a read-only `dmidecode` helper.

## Graphics drivers

Open **Graphics** to see the detected GPU, the active driver, the recommended driver, and the other packaged drivers available for this computer.

![Graphics driver selection](images/driver-center-graphics.png)

For NVIDIA hardware, use the entry marked **Recommended for this device** unless you have a specific compatibility requirement. Select the driver, apply the change, and restart the computer when prompted. If a kernel update leaves an installed NVIDIA driver without a kernel module for the running kernel, Driver Center flags the device for repair on the home page and **Graphics** page so you can rebuild or reinstall the driver in one click.

If an installed NVIDIA driver fails to bind to the GPU (so the session falls back to basic `simpledrm` display), Driver Center distinguishes between a missing kernel module, Secure Boot rejection on untrusted DKMS modules (without false alerts on Canonical prebuilt signed modules), and an unbound driver, and offers direct recovery actions (**Secure Boot**, **Repair & Reinstall**, or **Switch to Open Source**). Selecting the built-in open-source option (`xserver-xorg-video-nouveau`) works offline—even when Secure Boot trust is incomplete—pre-verifies the APT transaction so held packages or unrelated user packages depending on NVIDIA libraries are never removed automatically, and cleanly purges the proprietary NVIDIA graphics driver stack (including `/lib/modprobe.d/nvidia-graphics-drivers.conf` and `/etc/modprobe.d/nvidia-graphics-drivers-kms.conf`, triggering Dracut to refresh the initrd) while leaving unrelated packages such as `nvidia-container-toolkit` and `linux-firmware-nvidia-graphics` untouched.

On `amd64` computers with Intel integrated graphics or Intel Arc discrete GPUs, the **Intel Graphics** page includes an **Intel acceleration packages** section showing the installation status of optional video and compute acceleration packages (`intel-media-va-driver-non-free`, `libmfx-gen1.2`, and `intel-opencl-icd`) with individual one-click installation and explicit confirmation before replacing or removing any conflicting package.

![Intel Graphics acceleration packages in Driver Center](images/driver-center-intel-graphics.png)

For hardware-driver selection, Driver Center only offers drivers reported as suitable by Ubuntu's hardware-driver system (alongside the curated Intel acceleration packages above). It does not download arbitrary installer files from a vendor website.

## Software rendering (`llvmpipe`) detection

If a physical computer falls back to CPU software rendering (Mesa's `llvmpipe` rasterizer)—for example, when a discrete GPU driver is missing, unloaded, or incompatible with the running kernel—desktop animations stutter and hardware video/3D acceleration is unavailable. Starting in AnduinOS **2.0.8** and **2.1.2**, Driver Center automatically detects bare-metal `llvmpipe` rendering and alerts you with an actionable warning while avoiding false alarms in virtual machines.

### Detection pipeline and VM skip policy

During each read-only hardware scan (`detect_software_rendering()` in `anduinos_driver_center/core.py`), Driver Center runs a strict, fail-closed sequence requiring zero administrator privileges and writing zero files:

1. **Virtualization guard first (`systemd-detect-virt`, 3 s timeout):** Driver Center checks `systemd-detect-virt` before probing any GPU renderer. If exit code is `0` (indicating KVM, QEMU, VMware, VirtualBox, container, or any other virtualized environment), software-rendering warnings are skipped immediately (`virtualized=True`). If `systemd-detect-virt` fails or returns anything other than exit code `1` with stdout `none`, the check **fails closed** (`active=False`) rather than guessing.
2. **Three-tier active OpenGL / EGL renderer probe (3 s timeout each):** On confirmed bare metal (`none`), Driver Center reads the active session renderer string in order, stopping at the first valid result:
   * Tier 1: `glxinfo -B` (extracting the `OpenGL renderer string:` / `Device:` line)
   * Tier 2: `eglinfo -B`
   * Tier 3: Headless `libEGL` + `libGLESv2` (`glGetString(GL_RENDERER)`) Python `ctypes` fallback if neither `glxinfo` nor `eglinfo` is installed.
3. **Warning placement:** When the detected renderer matches `llvmpipe` on bare metal, Driver Center surfaces a **Graphics acceleration unavailable** warning card in **Home → System Health Spotlight** (linking directly to the detected GPU driver page or **Intel Graphics**, or offering **Scan again** if no packaged GPU page is present) and displays an inline warning banner at the top of the **Graphics** page.

### Verifying software rendering from the terminal

```bash title="Check virtualization status and active OpenGL/EGL renderer"
# Confirm bare-metal status (exit 1 + 'none' on bare metal; exit 0 inside VMs/containers)
systemd-detect-virt; echo "exit=$?"

# Inspect active OpenGL or EGL renderer (look for 'llvmpipe' vs hardware GPU name)
glxinfo -B 2>/dev/null | grep -iE 'OpenGL renderer|Device:'
eglinfo -B 2>/dev/null | grep -iE 'OpenGL.*renderer|Device:'
```

## Additional hardware drivers (cameras, Wi-Fi, Ethernet, VM & OEM support)

On systems where `ubuntu-drivers devices` reports non-GPU hardware—such as Intel IPU6/IPU7 MIPI cameras (`intel-ipu6-dkms`, `intel-ipu7-dkms`), Meteor Lake camera bridges (`intel-usbio-dkms`, `intel-vision-dkms`), Broadcom/Realtek network adapters (`bcmwl-kernel-source`, `r8168-dkms`), virtualization guest packages (`open-vm-tools-desktop`, `virtualbox-guest-x11`), or DMI-matched OEM support packages (`lenovo-cfgservice`, `lenovo-fccunlock`)—Driver Center classifies each device by package family, bus, and PCI class with a distinct sidebar icon and descriptive name (for example, **Intel Camera (IPU6)** instead of a duplicate **Intel** monitor entry), while keeping **Intel Graphics** visible alongside it on both **Home** and the sidebar.

* **Clean state cards for single-package and DMI OEM devices:** Instead of forcing a single-option or multi-package OEM device into a mutually exclusive radio selector, Driver Center renders clean status rows—showing only green check marks when active and healthy, and offering **Install Driver**, **Update**, or **Repair & Reinstall** only when action is needed.
* **Direct APT and DKMS management without private state files:** Because upstream `ubuntu-drivers install <package>` ignores non-recommended packages, `/usr/libexec/anduinos-driver-center/driver-helper` installs or reinstalls allowlisted non-NVIDIA packages directly through APT. Only packages that declare a `dkms` dependency install `linux-headers-$(uname -r)`, run `dkms autoinstall` and `depmod`, and require Secure Boot MOK enrollment; pure userspace and DMI OEM packages (such as `open-vm-tools-desktop` and `lenovo-cfgservice`) install without requiring Secure Boot MOK setup or a kernel module.
* **Non-PCI sysfs inspection:** USB and ACPI devices inspect only their own sysfs `driver` symlink (never an ancestor PCI host controller), and known DKMS auxiliary modules (such as `intel-ipu6-psys` alongside the in-tree `intel-ipu6` PCI driver) are verified against the running kernel with `modinfo`.
* **Managing or removing from the terminal:** Driver Center intentionally omits one-click uninstall buttons for non-GPU hardware packages to prevent accidentally removing network or platform support. Advanced users can inspect, install, rebuild, or remove any of these packages directly with standard APT and DKMS tools:

```bash title="Inspect, install, or remove non-GPU ubuntu-drivers packages manually"
# List hardware and allowlisted driver packages detected on this machine
ubuntu-drivers devices

# Install a specific non-GPU driver package directly via APT
sudo apt update
sudo apt install -y intel-ipu6-dkms

# Verify DKMS module build and signature for the running kernel
dkms status
modinfo intel-ipu6-psys

# Remove a non-GPU driver package cleanly
sudo apt remove intel-ipu6-dkms
```

### Dual-GPU discrete graphics launch (`switcheroo-control`)

On laptops and desktops with both an integrated GPU and a discrete GPU (for example, Intel/AMD + NVIDIA), AnduinOS preinstalls `switcheroo-control` (recommended by `anduinos-desktop-core`) so you can right-click an application in the Start menu, taskbar, GNOME Overview, or desktop icons and choose **Launch using Discrete Graphics Card**, while honoring `.desktop` launchers that set `PrefersNonDefaultGPU=true`.

On single-GPU computers, the menu item stays hidden automatically (`HasDualGpu=false`). The service is standard upstream `switcheroo-control` and can be inspected, used from the terminal, or removed cleanly without affecting Driver Center:

```bash title="Inspect and test dual-GPU offloading with switcherooctl"
# List detected GPUs and which one is marked default
switcherooctl list

# Launch a specific application on the discrete GPU from the terminal
switcherooctl launch glxinfo -B

# Check the D-Bus service powering the right-click menu
systemctl status switcheroo-control.service
```

If **Launch using Discrete Graphics Card** does not appear on a dual-GPU system, confirm that `switcheroo-control.service` is active, that `switcherooctl list` reports two GPUs (meaning both kernel graphics drivers loaded properly), and—on older systems upgraded through APT—that the `switcheroo-control` package is installed (`sudo apt install switcheroo-control`).

## Audio support

The **Audio Support** page checks the firmware, ALSA profiles, kernel modules, and active audio driver used by the computer. If an AnduinOS audio support package is missing, Driver Center can install the known package set for you.

![Audio support status](images/driver-center-audio.png)

A green result means the operating-system side of the audio stack is present. It does not guarantee that every physical jack, microphone, or Bluetooth headset is configured correctly.

## Printing and scanning

The **Printing Support** page reports whether printing is enabled, whether CUPS is running, which printers are configured, and whether the common printing packages are present.

![Printing support status](images/driver-center-printing.png)

The **Printing available on this computer** switch controls the printing services without uninstalling them. Turn it off only if you do not use printing and want the services disabled. Legacy printer drivers and scanning tools are optional on computers that use modern driverless IPP printers.

## Xbox controllers and universal controller permissions

The **Xbox Controller Support** page manages two complementary layers of game-controller support:

* **Xbox Bluetooth driver (`anduinos-xbox-controller-driver` / `xpadneo`):** Optional DKMS kernel module improving Bluetooth mapping, rumble, battery reporting, and compatibility for modern Xbox controllers. After installing or changing this driver, restart the computer; if a previously paired controller behaves incorrectly, remove it from Bluetooth settings and pair it again. When Secure Boot is enabled, the DKMS module must be signed by a certificate enrolled in the machine's MOK trust store—Driver Center checks this before installing and directs you to **Secure Boot** when action is needed.
* **Universal controller permissions (`steam-devices`):** Preinstalled by default via `anduinos-desktop` (and also recommended by `anduinos-xbox-controller-driver`). This lightweight upstream Debian/Ubuntu udev-rules package installs only `/usr/lib/udev/rules.d/60-steam-input.rules` and `/usr/lib/udev/rules.d/60-steam-vr.rules`—it does not install Steam itself, runs zero background daemons, and requires no kernel module or Secure Boot signing. These rules grant the active local desktop session (`TAG+="uaccess"`) raw HID and `/dev/uinput` access for PlayStation, Nintendo Switch, Valve, VR, and third-party controllers, and allow Flatpak Steam (`com.valvesoftware.Steam`) to start without prompting users to install `steam-devices` via APT.

![Xbox controller support](images/driver-center-xbox.png)

### Managing and opting out

Because `steam-devices` is installed as a `Recommends` package, users who install Valve's standalone `steam-launcher` `.deb` have `steam-devices` seamlessly replaced by `steam-launcher`'s equivalent rules (and Driver Center recognizes both packages as installed). Users who prefer not to grant active console sessions `/dev/uinput` or raw HID controller access can remove it without affecting `anduinos-desktop`:

```bash
sudo apt remove steam-devices
```

If it is ever removed manually, Driver Center's **Home** page remains green (**All Systems Ready**), while the **Universal controller permissions** card on this page offers a one-click **Install Rules** button to restore only `steam-devices` without installing the Xbox DKMS driver.

## Fingerprint readers

The **Fingerprint Reader** page appears automatically under **Hardware & Drivers** whenever a fingerprint sensor is detected on the system (and stays hidden on desktops or virtual machines without fingerprint hardware).

AnduinOS preinstalls the standard upstream fingerprint stack (`fprintd`, `libpam-fprintd`, `libfprint-2-2`, and `libfprint-2-tod1`). Driver Center classifies hardware dynamically without maintaining a hardcoded vendor list:

* **Supported hardware (recognized by `fprintd`):** Displays the detected sensor, the status of the four upstream support packages, and `fprintd.service` health (typically `Available (on-demand)` via D-Bus activation). When everything is healthy, click **Open User Settings** to enroll fingerprints directly in **Settings → System → Users**. If a package was removed or `fprintd.service` is broken, Driver Center offers one-click **Install Fingerprint Support** / **Repair & Reinstall** via `/usr/libexec/anduinos-driver-center/driver-helper`.
* **Missing packages or broken `fprintd` service:** If a USB fingerprint sensor is present while any required package is missing or `fprintd.service` is in a failed state, Driver Center surfaces a repair prompt rather than misreporting the hardware as unsupported.
* **Unsupported hardware (detected on USB, not recognized by `fprintd`):** Many laptop sensors (for example, certain Goodix or FocalTech chips) use proprietary encrypted protocols without official Linux drivers from the manufacturer. Driver Center displays the device name and USB `VID:PID` (with one-click **Copy USB ID**), explains that the limitation is upstream driver availability rather than missing AnduinOS packages, and provides direct links to the upstream `libfprint` Supported/Unsupported lists, the `linux-hardware.org` entry for that exact USB ID, and a pre-filled web search. Driver Center intentionally does not download or compile unofficial reverse-engineered drivers because they can break system `libfprint` updates or fail to provide a real security barrier.

Driver Center never modifies `/etc/pam.d/common-auth`, `sudo`, or Polkit PAM configurations automatically.

### Managing and troubleshooting from the terminal

```bash title="Inspect fingerprint hardware, fprintd status, and enroll from the terminal"
# Check USB vendor/product IDs (VID:PID) for built-in or external sensors
lsusb | grep -iE 'finger|biometric'

# Query devices recognized by fprintd over D-Bus
busctl call net.reactivated.Fprint /net/reactivated/Fprint/Manager net.reactivated.Fprint.Manager GetDevices

# Check the four standard fingerprint packages and on-demand service
dpkg -l fprintd libpam-fprintd libfprint-2-2 libfprint-2-tod1
systemctl status fprintd.service

# Enroll, list, or verify fingerprints on a supported reader
fprintd-enroll
fprintd-list "$USER"
fprintd-verify
```

## Displays and refresh rate

The **Displays** page appears automatically under **Hardware & Drivers** whenever active monitors are reported by the desktop session, and also integrates with the **System Health Spotlight** and **System status** cards on **Home**.

![Displays and refresh rate status](images/driver-center-displays.png)

For each connected monitor, Driver Center displays the monitor model, connector (for example `DP-1` or `HDMI-1`), primary-monitor indicator, resolution and scale, current refresh rate, all refresh rates supported at the current resolution, and—when reported by GNOME Mutter—Variable Refresh Rate (VRR) range and High Dynamic Range (HDR) capability.

### Refresh-rate health check policy

High-refresh-rate gaming and creator monitors frequently default to `60 Hz` after a fresh operating system or GPU driver installation. Driver Center applies a conservative, same-resolution rule:

* **Warning triggered:** A monitor supports **`75 Hz` or higher** at its **current resolution**, yet is currently running **below `75 Hz`** (for example, `60 Hz` on a `144 Hz`, `165 Hz`, `240 Hz`, or `280 Hz` panel). Driver Center highlights the display on the **Home** health spotlight, sidebar, and **Displays** page with an **Open Display Settings** action.
* **No warning:** Standard `60 Hz` panels never trigger false alarms, and setting a high-refresh-rate monitor to **`75 Hz` or higher** (such as intentionally running a `280 Hz` monitor at `120 Hz` to save power or reduce fan noise) immediately clears the warning. Modes only available at lower resolutions do not trigger warnings while using a higher native resolution.
* **Safe handoff:** Clicking **Open Display Settings** launches `gnome-control-center display` directly rather than modifying display modes inside Driver Center. This reuses GNOME's native 15-second automatic revert dialog so an incompatible cable or mode cannot leave the screen blank. After changing the refresh rate in GNOME Settings, click **Refresh** in Driver Center (or reopen it) to re-read the updated mode.

### Inspecting displays from the terminal

Driver Center performs only a read-only session D-Bus query and never writes display configuration files or requires administrator privileges. Advanced users can inspect the exact same Mutter state from the terminal:

```bash title="Query active monitors, modes, VRR, and HDR state via GNOME Mutter D-Bus"
gdbus call --session \
  --dest org.gnome.Mutter.DisplayConfig \
  --object-path /org/gnome/Mutter/DisplayConfig \
  --method org.gnome.Mutter.DisplayConfig.GetCurrentState

# Open GNOME Display Settings directly
gnome-control-center display
```

## Secure Boot and driver signing

The **Secure Boot** page separates these conditions for the new AMD64 and ARM64 boot stack:

1. Secure Boot is enabled in the computer's firmware.
2. A local AnduinOS MOK certificate exists.
3. The certificate permits both GRUB and kernel-module signing.
4. The certificate is enrolled in shim's MOK trust store.
5. Third-party kernel modules have trusted signatures and automatic signing is configured.
6. The AnduinOS GRUB/shim packages are installed and the deployed GRUB is signed and trusted.

![Secure Boot trust status](images/driver-center-secure-boot.png)

Follow the action next to any condition requiring attention; certificate enrollment still requires confirmation in MokManager after restarting. Once enrolled, the new identity is used without a separate **Use** step.

Ordinary updates do not forcibly replace Ubuntu's signed bootloader in the background, and a module-only certificate or absent AnduinOS GRUB package does not by itself mean that an existing Ubuntu boot chain is immediately broken. However, existing UEFI AMD64 and ARM64 installations are recommended to migrate to the AnduinOS bootloader from this page (or via the Control Panel startup prompt) to avoid upstream Ubuntu GRUB limitations such as future removal of Btrfs `/boot` support. See the [boot-stack guide](../../../Install/Secure-Boot-Signing-Architecture.md) for details, and the [Secure Boot Guide](../../../Install/First-Boot-For-Secure-Boot.md) for enrollment and recovery.

Signing readiness is not a hardware functionality test. A signed module may still need a restart, device pairing, or hardware-specific configuration.

## Device firmware

The **Device Firmware** page uses the system `fwupd` service. It lists supported devices, refreshes firmware metadata, installs available updates, reports progress, and records update history.

![Device firmware status](images/driver-center-firmware.png)

Not every device supports firmware updates through Linux. A device missing from this list may require an update supplied by its manufacturer. Keep the computer connected to power and do not interrupt a firmware update. Restart when Driver Center requests it.

## Disk Encryption & Recovery Environment (AnduinOS 2 Pro)

When AnduinOS 2 Pro is activated (`/etc/anduinos/license-signed.json`, verified locally via `anduinos-about` with no network call required), two additional pages appear under **Firmware & Security**:

* **Disk Encryption:** Reports encryption coverage for the root volume, personal files (Home), and disk swap (distinguishing `zram` from disk swap). Plaintext installations are valid and never flagged as faults, with credential controls hidden to keep the page uncluttered. Encrypted installations provide management controls under **Unlock credentials**:
  * **Driverless European keyboard unlock & password-preserving migration:** Automatically detects your active desktop XKB layout from GNOME `org.gnome.desktop.input-sources` (falling back to `/etc/default/keyboard`) and maintains a keymap-equivalent LUKS2 keyslot (slot `3`, `Argon2id` 64 MiB) recorded in LUKS2 token v2 so you can type your disk password directly at boot without pre-boot keyboard drivers. Existing encrypted systems with a legacy GRUB keyboard setting (`$5` in the ESP stub) can migrate in one click without changing their password, automatically cleaning up the legacy ESP argument. See [Boot Unlock Keyboard Layouts & Migration](../../../Skills/System-Management/GRUB-Display-Modes.md#boot-unlock-keyboard-layouts-luks2-token-v2-and-migration).
  * **Password and emergency recovery key actions:** Change your disk password, rotate the 48-character layout-invariant emergency recovery key (`alpha48`), or reset a forgotten disk password using the recovery key (legacy `hex48` recovery keys remain accepted).
  * Boot display settings (including **Text console (compatibility)** for older UEFI firmware) are managed in **Control Panel → Startup and Boot**; see [GRUB Display Modes](../../../Skills/System-Management/GRUB-Display-Modes.md#encrypted-uefi-disk-unlock-display-modes-and-text-console-controls) for 1080p-capped graphical unlock, the silent `Shift`/`Esc` text-console hotkeys, and command-line inspection.
* **Recovery Environment:** Verifies AnduinOS Bootloader readiness, the dedicated ext4 recovery partition, the `anduinos-recovery-env` package, and the GRUB recovery menu entry, and can prepare or repair the recovery environment on Btrfs installations.

On Community editions, these two pages stay hidden from the sidebar and never trigger System Health Spotlight warnings; clicking their **Pro feature** cards on **Home** opens **About AnduinOS** (`aosver`).

## Advanced Administration, CLI Equivalents & Managed System Files

Advanced users and system administrators can inspect, script, or undo every action Driver Center performs using standard Linux commands—Driver Center writes no opaque binary state database and keeps all mutations inside documented, auditable paths.

### Restricted Polkit Helpers

Privileged actions never run arbitrary shell commands from the GUI; they pass through fixed allowlisted helpers governed by Polkit:

| Helper Path | Purpose |
| --- | --- |
| `/usr/libexec/anduinos-driver-center/driver-helper` | Installs/updates allowlisted drivers (NVIDIA via `ubuntu-drivers`, non-NVIDIA `ubuntu-drivers` packages directly via APT + DKMS when applicable, `xpadneo-dkms`, and audio/printing/fingerprint/Intel acceleration packages), toggles CUPS units, manages Intel GRUB parameters, updates LUKS2 credentials, and runs recovery steps. |
| `/usr/libexec/anduinos-driver-center/memory-helper` | Read-only SMBIOS DIMM probe (`dmidecode`) returning an allowlist of memory specs without serial numbers. |
| `/usr/libexec/anduinos-driver-center/recovery-probe` | Read-only probe for recovery partition and GRUB entry state. |

### System Files Read or Modified

| Area | Managed / Inspected Paths | Notes |
| --- | --- | --- |
| Intel Graphics parameters | `/etc/default/grub.d/99-anduinos-intel-graphics.cfg`<br>`/var/lib/anduinos-driver-center/intel-graphics/` | Appends validated `i915`/`xe` parameters without replacing `/etc/default/grub`. Reset from recovery console with `sudo /usr/libexec/anduinos-driver-center/driver-helper intel-reset && sudo reboot`. |
| Secure Boot & DKMS signing | `/var/lib/anduinos-secureboot/`<br>`/var/lib/shim-signed/mok/MOK.{priv,der}`<br>`/etc/dkms/framework.conf.d/anduinos-sb-sign.conf` | Managed by `anduinos-secureboot-toolkit`; original configs are backed up under `/var/lib/anduinos-secureboot/backups/signing-*`. |
| Disk Encryption (Pro) | LUKS2 header token `0` (`anduinos-credentials` v2) & keyslots `0`–`3`<br>`/etc/anduinos-luks/machine.key` (read-only)<br>`/boot/efi/EFI/AnduinOS/grub.cfg` (legacy `$5` cleanup on migration) | Internal machine key (slot `2`) is untouched; credential roles and `keymap_layout` live in LUKS2 token v2 (zero secrets) so Btrfs rollbacks preserve policy. Migration atomically removes legacy `$5` ESP stub args under Secure Boot + `dpkg` locks. |
| Software rendering check | Read-only `systemd-detect-virt`, `glxinfo -B`, `eglinfo -B`, or headless `libEGL`/`libGLESv2` | Zero files created or modified; no Polkit/root elevation; automatically skips VMs and containers. |
| Recovery Environment (Pro) | `/var/lib/anduinos-recovery-env/volume.json`<br>`/var/lib/anduinos-driver-center/recovery-partition/`<br>`/boot/grub/grub.cfg` | Partition and menu metadata for the independent snapshot recovery boot entry. |
| Pro license status | `/etc/anduinos/license-signed.json` (read-only) | Read locally by `anduinos-about` (`aosver`). |
| Printing & packages | `cups.service`, `cups.socket`, `cups-browsed.service`, `ipp-usb.service` | Disabling printing masks services without uninstalling packages; re-enabling unmasks and starts them. |
| Dual-GPU offload | `switcheroo-control.service` (`switcheroo-control` package) | Recommended by `anduinos-desktop-core`; exposes D-Bus `net.hadess.SwitcherooControl` (`HasDualGpu`) for on-demand discrete GPU launches and can be cleanly removed via `sudo apt remove switcheroo-control`. |
| Fingerprint support | `fprintd.service`, `fprintd`, `libpam-fprintd`, `libfprint-2-2`, `libfprint-2-tod1` (read-only `/sys/bus/usb/devices` & D-Bus `net.reactivated.Fprint`) | No custom config files are created and PAM files (`/etc/pam.d/common-auth`) are never modified automatically; repair actions reinstall the four standard packages, unmask, and restart `fprintd.service`. |
| Displays & refresh rate | Session D-Bus `org.gnome.Mutter.DisplayConfig.GetCurrentState` (read-only) | Zero system or user files are created or modified and no Polkit/root elevation is requested; mode changes are delegated to `gnome-control-center display` (which manages `~/.config/monitors.xml` via GNOME Mutter). |

### Command-Line Equivalents

```bash
# Inspect and install recommended hardware drivers
ubuntu-drivers devices
sudo ubuntu-drivers install

# Install or remove a specific non-recommended ubuntu-drivers package (e.g. Intel IPU6 camera or Lenovo OEM)
sudo apt install -y intel-ipu6-dkms
sudo apt remove intel-ipu6-dkms

# Inspect and apply LVFS device firmware updates
fwupdmgr get-devices
fwupdmgr refresh && fwupdmgr get-updates
sudo fwupdmgr update

# Inspect Secure Boot, MOK enrollment, and DKMS signing status
mokutil --sb-state
dkms status
anduinos-securebootctl status

# Reset Intel Graphics kernel overrides if needed
sudo /usr/libexec/anduinos-driver-center/driver-helper intel-reset

# Inspect or toggle printing services manually
systemctl status cups.service

# Inspect detected GPUs and dual-GPU offload service
switcherooctl list
systemctl status switcheroo-control.service

# Inspect fingerprint reader status and service
fprintd-list "$USER"
systemctl status fprintd.service

# Inspect connected monitors, refresh rates, VRR, and HDR via Mutter D-Bus
gdbus call --session --dest org.gnome.Mutter.DisplayConfig --object-path /org/gnome/Mutter/DisplayConfig --method org.gnome.Mutter.DisplayConfig.GetCurrentState
```

## Troubleshooting

If the window becomes blank after the hardware scan or a refresh, update `anduinos-driver-center` and reopen it. AnduinOS 2.0.5 fixes a failure while building the hardware navigation and Secure Boot summary; this symptom alone does not establish that a driver installation failed.

If a page cannot refresh or install a package:

1. Confirm that the computer can reach the configured software source.
2. Refresh the package index with `sudo apt update`.
3. Reopen Driver Center and repeat the check.
4. If package management was interrupted, run `sudo dpkg --audit` and resolve any reported issue before installing another driver.

For command-line alternatives and hardware-specific guidance, see [Install Drivers](../../../Install/Install-Drivers.md).
