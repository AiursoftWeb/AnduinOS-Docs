# Driver Center

Driver Center is the central place for checking hardware support in AnduinOS 2. It can inspect graphics, audio, printing, Xbox controllers, Secure Boot, and device firmware from one window.

Open the application menu, search for **Driver Center**, and launch it. The home page summarizes each area and shows whether action is required.

![Driver Center home page](images/driver-center-home.png)

Most checks do not require administrator access. Driver Center asks for authentication only when an operation needs to install a package, change a service, repair driver signing, or update firmware.

## Graphics drivers

Open **Graphics** to see the detected GPU, the active driver, the recommended driver, and the other packaged drivers available for this computer.

![Graphics driver selection](images/driver-center-graphics.png)

For NVIDIA hardware, use the entry marked **Recommended for this device** unless you have a specific compatibility requirement. Select the driver, apply the change, and restart the computer when prompted. If a kernel update leaves an installed NVIDIA driver without a kernel module for the running kernel, Driver Center flags the device for repair on the home page and **Graphics** page so you can rebuild or reinstall the driver in one click.

On `amd64` computers with Intel integrated graphics or Intel Arc discrete GPUs, the **Intel Graphics** page includes an **Intel acceleration packages** section showing the installation status of optional video and compute acceleration packages (`intel-media-va-driver-non-free`, `libmfx-gen1.2`, and `intel-opencl-icd`) with individual one-click installation and explicit confirmation before replacing or removing any conflicting package.

![Intel Graphics acceleration packages in Driver Center](images/driver-center-intel-graphics.png)

For hardware-driver selection, Driver Center only offers drivers reported as suitable by Ubuntu's hardware-driver system (alongside the curated Intel acceleration packages above). It does not download arbitrary installer files from a vendor website.

## Audio support

The **Audio Support** page checks the firmware, ALSA profiles, kernel modules, and active audio driver used by the computer. If an AnduinOS audio support package is missing, Driver Center can install the known package set for you.

![Audio support status](images/driver-center-audio.png)

A green result means the operating-system side of the audio stack is present. It does not guarantee that every physical jack, microphone, or Bluetooth headset is configured correctly.

## Printing and scanning

The **Printing Support** page reports whether printing is enabled, whether CUPS is running, which printers are configured, and whether the common printing packages are present.

![Printing support status](images/driver-center-printing.png)

The **Printing available on this computer** switch controls the printing services without uninstalling them. Turn it off only if you do not use printing and want the services disabled. Legacy printer drivers and scanning tools are optional on computers that use modern driverless IPP printers.

## Xbox controllers

The **Xbox Controller Support** page manages the optional xpadneo driver used by newer Xbox Bluetooth controllers.

![Xbox controller support](images/driver-center-xbox.png)

After installing or changing the driver, restart the computer. If a previously paired controller behaves incorrectly, remove it from Bluetooth settings and pair it again.

When Secure Boot is enabled, the controller driver must also be signed by a certificate enrolled in the machine's MOK trust store. Driver Center checks this before installing the driver and directs you to the Secure Boot page when action is needed.

## Secure Boot and driver signing

The **Secure Boot** page separates these conditions for the new AMD64 and ARM64 boot stack:

1. Secure Boot is enabled in the computer's firmware.
2. A local AnduinOS MOK certificate exists.
3. The certificate permits both GRUB and kernel-module signing.
4. The certificate is enrolled in shim's MOK trust store.
5. Third-party kernel modules have trusted signatures and automatic signing is configured.
6. The AnduinOS GRUB/shim packages are installed and the deployed GRUB is signed and trusted.

![Secure Boot trust status](images/driver-center-secure-boot.png)

The screenshot shows an earlier interface. New versions add certificate permissions and bootloader checks. Follow the action next to the condition requiring attention; certificate enrollment still requires confirmation in MOKManager after restarting. Once enrolled, the new identity is used without a separate **Use** step.

Ordinary updates do not forcibly replace Ubuntu's signed bootloader in the background, and a module-only certificate or absent AnduinOS GRUB package does not by itself mean that an existing Ubuntu boot chain is immediately broken. However, existing UEFI AMD64 and ARM64 installations are recommended to migrate to the AnduinOS bootloader from this page (or via the Control Panel startup prompt) to avoid upstream Ubuntu GRUB limitations such as future removal of Btrfs `/boot` support. See the [boot-stack guide](../../../Install/Secure-Boot-Signing-Architecture.md) for details, and the [Secure Boot Guide](../../../Install/First-Boot-For-Secure-Boot.md) for enrollment and recovery.

Signing readiness is not a hardware functionality test. A signed module may still need a restart, device pairing, or hardware-specific configuration.

## Disk encryption

On installations with disk encryption enabled, the **Disk Encryption** page reports encryption status for system files, personal files (Home), and swap, and provides management controls under **Unlock credentials**:

- **Boot unlock keyboard layout:** Choose between the firmware default (usually US) or a supported European pre-boot layout (`de`, `fr`, `gb`, `it`). When a non-US layout is selected, the boot menu still offers a firmware-keyboard fallback with inline US key-mapping hints.
- **Boot unlock interface:** Switch between **Graphical** and **Text mode (compatibility)** if older UEFI firmware renders a blank screen at the disk password prompt. Changing this setting updates `/boot/efi/EFI/AnduinOS/unlock-grubenv` (and `/boot/efi/EFI/BOOT/unlock-grubenv` when present) and synchronizes **Control Panel → Startup and Boot → Boot display**.
- **Password and emergency recovery key actions:** Change your disk password, replace the emergency recovery key, or reset a forgotten disk password using the recovery key.

On unencrypted installations, **Boot unlock interface** and credential controls are hidden to keep the page uncluttered. See [GRUB Display Modes](../../../Skills/System-Management/GRUB-Display-Modes.md#encrypted-uefi-disk-unlock-automatic-text-fallback-and-manual-controls) for automatic blank-screen recovery, the `Shift` hotkey, and command-line inspection.

## Device firmware

The **Device Firmware** page uses the system `fwupd` service. It lists supported devices, refreshes firmware metadata, installs available updates, reports progress, and records update history.

![Device firmware status](images/driver-center-firmware.png)

Not every device supports firmware updates through Linux. A device missing from this list may require an update supplied by its manufacturer. Keep the computer connected to power and do not interrupt a firmware update. Restart when Driver Center requests it.

## Troubleshooting

If the window becomes blank after the hardware scan or a refresh, update `anduinos-driver-center` and reopen it. AnduinOS 2.0.5 fixes a failure while building the hardware navigation and Secure Boot summary; this symptom alone does not establish that a driver installation failed.

If a page cannot refresh or install a package:

1. Confirm that the computer can reach the configured software source.
2. Refresh the package index with `sudo apt update`.
3. Reopen Driver Center and repeat the check.
4. If package management was interrupted, run `sudo dpkg --audit` and resolve any reported issue before installing another driver.

For command-line alternatives and hardware-specific guidance, see [Install Drivers](../../../Install/Install-Drivers.md).
