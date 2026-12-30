# Install Driver

For missing Wi-Fi or Bluetooth, start with [network troubleshooting](./Troubleshoot-Network-and-Bluetooth.md). For Dummy Output or microphone failures, see [sound troubleshooting](./Troubleshoot-Sound.md).

After installing AnduinOS, hopefully all devices are functioning properly. However, if you find that some devices are not working as expected, you may need to install additional drivers. This guide will show you how to install drivers on AnduinOS.

!!! note "Non-open source drivers"

    Some drivers are not open source and may have licensing restrictions. Please make sure you have the right to use these drivers before installing them.

## (Recommended) Using Driver Center

The easiest way to inspect and install supported hardware drivers is the built-in **Driver Center**. It checks graphics, audio, printing, Xbox controller, Secure Boot, and firmware support from one place.

1. Open the application menu and launch **Driver Center**.
2. Select the hardware category that needs attention.
3. Review the detected hardware and recommended action.
4. Apply the change and restart when requested.

See the complete [Driver Center guide](../Applications/System/Driver-Center/Driver-Center.md) for each hardware page.

For more detailed guides on specific drivers, see the sections below.

## NVIDIA Graphics Driver

To install the NVIDIA graphics driver, please follow the detailed [NVIDIA Drivers Installation Guide](./Install-Nvidia-Drivers.md).

## Intel Graphics Driver

Intel's display kernel drivers (`i915` and `xe`) are built into the Linux kernel, so basic display output works out of the box. On `amd64` computers with Intel integrated graphics or Intel Arc discrete GPUs, optional packages provide hardware video acceleration and OpenCL compute support:

- `intel-media-va-driver-non-free` — VA-API hardware video decoding and encoding (non-free)
- `libmfx-gen1.2` — Intel Quick Sync Video / oneVPL media runtime
- `intel-opencl-icd` — OpenCL GPU compute runtime

If you selected **Install third-party drivers for this device** during an online AnduinOS installation (2.0.7 / 2.1.1 or newer), the installer already installs `intel-media-va-driver-non-free` and `libmfx-gen1.2` automatically without removing existing packages.

### (Recommended) Using Driver Center

You can check package status and install any missing Intel acceleration package directly in **Driver Center**:

1. Open **Driver Center** from the application menu.
2. Select **Intel Graphics** in the sidebar.
3. Review the **Intel acceleration packages** list—installed packages show a green check mark, while missing packages show a yellow warning icon and an **Install** button.
4. Click **Install** next to any package you want to add. If installing a package requires replacing or removing a conflicting package (such as replacing the free `intel-media-va-driver` package), Driver Center asks for confirmation first.

![Intel Graphics acceleration packages in Driver Center](../Applications/System/Driver-Center/images/driver-center-intel-graphics.png)

### (Alternative) Command Line Installation

If you prefer the command line, you can install the standard Ubuntu/AnduinOS repository packages directly via APT:

```bash title="Install Intel media and OpenCL acceleration packages via APT"
sudo apt update
sudo apt install -y intel-media-va-driver-non-free libmfx-gen1.2 intel-opencl-icd
```

!!! note "Package replacement"

    Installing `intel-media-va-driver-non-free` replaces the free `intel-media-va-driver` package if it is already installed.

### (Optional) Newer Upstream Intel Compute Stack

Most users do not need a third-party PPA. If you specifically require newer upstream Intel Level Zero or compute tooling beyond the default Ubuntu repositories, follow the official [Intel Graphics Installer for Linux](https://dgpu-docs.intel.com/driver/client/overview.html) guide (`ppa:kobuk-team/intel-graphics`).

## Intel NPU Driver

For some models of Intel CPU including `MeteorLake`, `ArrowLake` and `LunarLake`, you may notice that the Intel NPU is not working. To enable the Intel NPU, you need to install the Intel NPU driver.

Please download and install the driver following [Intel NPU Driver Installation Guide](https://github.com/intel/linux-npu-driver/releases/latest).

After installing the driver, reboot your system, and you will see device: `/dev/accel/accel0`.

You need to grant the `render` group persistent access to `/dev/accel/accel*` via a udev rule (changing permissions directly on `/dev/accel/accel0` with `chown`/`chmod` would be lost after reboot):

```bash title="Create a persistent udev rule for the Intel NPU device"
# Persist render group ownership and read/write permissions across reboots
echo 'SUBSYSTEM=="accel", KERNEL=="accel*", GROUP="render", MODE="0660"' | sudo tee /etc/udev/rules.d/99-intel-npu.rules > /dev/null
sudo udevadm control --reload-rules
sudo udevadm trigger --subsystem-match=accel
# Add your user to the render group
sudo usermod -a -G render "$USER"
# Log out and back in for the new group membership to take effect
```

You can use the NPU to run some AI models, like `DeepSeek R1`. For more details about how to use NPU to deploy AI models, please refer to the [Blog](https://anduin.aiursoft.com/post/2025/2/3/deepseek-r1-32b-with-npu).

## Xbox Controller Driver

By default, AnduinOS supports Xbox controllers. However, you may encounter issues with the latest Xbox controllers, such as the Xbox Series X controller (e.g., incorrect `LT` or `RT` triggers response). In this case, you need to install the advanced `xpadneo` driver.

### (Recommended) Using Driver Center

The easiest and safest way to install this driver—especially if you have **Secure Boot enabled**—is Driver Center, which checks module-signing trust before making the change:

1. Open **Driver Center** from the application menu.
2. Open **Xbox Controller Support**.
3. Click **Install Xbox Driver**.
4. Once completed, reboot your system. If you previously paired your controller, remove it from Bluetooth settings and re-pair it.

![Xbox Controller Support in Driver Center](../Applications/System/Driver-Center/images/driver-center-xbox.png)

### (Alternative) Command Line Installation

If you prefer to install via the command line, you can install the `anduinos-xbox-controller-driver` package directly. 

!!! warning "Secure Boot Requirements"

    If Secure Boot is enabled, open Driver Center's **Secure Boot** page and ensure it reports that the local certificate is trusted. AnduinOS configures DKMS to sign modules using that machine-local key.

Run the following commands to install the driver:

```bash title="Install Xbox controller driver via APT"
sudo apt update
sudo apt install -y anduinos-xbox-controller-driver
```

After installation, reboot your system. If you have previously connected the Xbox controller, you need to remove it from your Bluetooth devices and re-pair it.

!!! note "How does driver signing work?"

    If you have Secure Boot enabled and want to understand how module signing, DKMS, and Driver Center's Secure Boot repair actions work, see the [Secure Boot Signing Architecture](./Secure-Boot-Signing-Architecture.md) reference.

## Fingerprint Reader

AnduinOS ships with the standard upstream fingerprint stack (`fprintd`, `libpam-fprintd`, `libfprint-2-2`, and `libfprint-2-tod1`) preinstalled. Supported fingerprint sensors appear automatically in **Settings → System → Users** without manual driver installation.

If your fingerprint option does not appear in **Settings → System → Users**, open **Driver Center** and check the **Fingerprint Reader** page:

- When hardware is supported, Driver Center verifies all four packages and `fprintd.service`, offers one-click repair if anything is missing, and links straight to **Settings → System → Users**.
- When a sensor is detected on USB but not recognized by `libfprint` (common on proprietary encrypted laptop sensors without an official Linux driver from the manufacturer), Driver Center displays its USB `VID:PID` with one-click copy and links to `libfprint`'s official lists and `linux-hardware.org`.

See [Driver Center — Fingerprint readers](../Applications/System/Driver-Center/Driver-Center.md#fingerprint-readers) for architecture details and terminal diagnostics (`lsusb`, `busctl`, and `fprintd-enroll`).

## Build the Kernel

In case you bought very latest hardware, you may need to build the kernel from source to get the latest drivers. Please refer to the [Kernel Compilation](../Skills/Developing/Build-Your-Own-Kernel.md) guide for more information.
