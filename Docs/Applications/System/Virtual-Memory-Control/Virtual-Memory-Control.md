# Virtual Memory Control

Virtual Memory Control (`anduinos-swapcontrol-gtk`) visualizes how AnduinOS uses physical RAM, ZRAM, Zswap, and disk-backed Swap, shows which applications are consuming memory right now, manages supported virtual-memory settings, and checks hibernation readiness.

Open the application menu and search for **Virtual Memory Control** (or **Swap Control**), or open **Control Panel → System → Virtual Memory Settings** (searching Control Panel for **Memory Protection** or **Resource Allocation** also leads here).

The sidebar is organized into three groups:

- **Monitor**: **Overview** and **Memory Usage**
- **Configuration**: **Memory Compression**, **Disk Swap**, and **Memory Protection**
- **Tools**: **Stress Test**

## Memory overview

**Overview** opens cleanly without prompting for administrator authentication. It presents:

- **Memory Health Spotlight**: surfaces the highest-priority actionable configuration issue (such as conflicting ZRAM + Zswap, missing disk Swap, or suboptimal swappiness) with a direct navigation button, or turns emerald-green (**Optimal memory configuration**) when compression and disk Swap are tuned and consistent.
- **Live Hardware Memory Map**: automatically detects your machine topology (**Laptop**, **Desktop**, **SoC unified memory**, or **Virtual Machine**) from world-readable `/sys` and `/proc` data, scaling edge-to-edge across the card and drawing live per-module RAM usage (`Apps`, `ZRAM`, and reclaimable `Cache` without double-counting ZRAM inside active RAM) alongside **dual storage bars** on each drive—**Swap** usage on top and deduplicated **Disk** filesystem space below (counting multi-subvolume Btrfs layouts once). Hover over any CPU, RAM module, drive, fan, or battery to inspect detailed telemetry.
- **Unlock DIMM details**: click this optional button in the header to authenticate once via `dmidecode` if you want exact SMBIOS physical DIMM slot order (preserving empty slots on 2-slot and 4-slot motherboards), memory speed (`MT/s`), vendor, and part numbers populated in the hardware map and tooltips.
- **Top Memory Consumers**: previews the top three applications consuming physical RAM and Swap, with a **View all** link to **Memory Usage**.

![Virtual Memory Control overview](images/memory-overview.png)

A green **Optimal memory configuration** result means the detected compression and disk-Swap arrangement is internally consistent. It does not mean that every workload will fit in memory, and it is not a disk-health check.

!!! note "Hardware map scope"

    Because Linux user space cannot attribute individual physical pages to a specific DIMM module, the `Apps / ZRAM / Cache` fill inside each populated RAM slot distributes total system memory usage proportionally across populated modules. On 8-slot workstation or HEDT motherboards, total installed RAM and DIMM summaries reflect all modules, while the desktop chassis schematic renders the first four physical slots.

## Memory Usage (per-application monitor)

Open **Memory Usage** to inspect live per-application memory consumption without root privileges (aggregated from `/proc/<pid>/status`):

- Displays physical RAM (`VmRSS`), total swapped pages (`VmSwap`), and—when ZRAM is active—the estimated physical RAM footprint occupied inside ZRAM based on the live compression ratio.
- Supports real-time keyword filtering and sorting by **Physical RAM**, **Swapped**, or **Total Footprint**.

## Understand the three Swap mechanisms

- **ZRAM** creates a compressed block device in RAM. AnduinOS enables it by default for responsive desktop behavior under memory pressure.
- **Disk Swap** uses a partition or compatible Swap file as slower overflow storage.
- **Zswap** compresses pages in a RAM cache before writing them to an existing disk-backed Swap device.

Use ZRAM or Zswap, not both. Running both creates two competing compressed-memory layers and wastes memory and CPU.

## Configure Memory Compression (ZRAM & Zswap)

Open **Memory Compression** to inspect existing ZRAM devices, view live compression savings, or create/remove ZRAM devices. Changes are stored declaratively in `/etc/default/anduinos-zram` and applied by `anduinos-swap-config` at boot.

The AnduinOS default uses ZRAM (`lz4`, 50% of RAM, priority `100`) and recommends `vm.swappiness=100`. With fast compressed RAM available, this value allows the kernel to move idle anonymous pages into ZRAM while retaining useful filesystem cache.

Below the ZRAM list, the collapsible **Zswap (Alternative Compressed Cache)** section manages `/etc/default/anduinos-zswap` for workloads that prefer disk-backed compressed cache instead of ZRAM. Enable Zswap only when an active disk-backed Swap partition or file exists, and disable ZRAM first so the two mechanisms do not compete.

## Configure Disk Swap, Hibernation, and Swappiness

The **Disk Swap** page shows the installer-managed Swap partition, supports a supplementary `/swapfile` on compatible filesystems, reports hibernation readiness, and exposes kernel `vm.swappiness` tuning (with a one-click **Use recommended** shortcut).

![Virtual memory and Disk Swap configuration](images/swap-configuration.png)

### Swap partition

The installer creates a dedicated Swap partition for both Btrfs and Ext4 installations. Virtual Memory Control displays its device, capacity, and current use, but does not resize it while the system is running. Online resizing could require moving the adjacent root partition and is not a safe ordinary settings operation.

The installer chooses the size according to available disk space and memory while preserving at least 20 GiB for the operating system. The target is capped at 64 GiB and never smaller than 2 GiB.

### Swap file

On compatible filesystems (`ext2`, `ext3`, `ext4`, `xfs`), Virtual Memory Control can enable, disable, or resize `/swapfile` and keeps `/etc/fstab` consistent.

On the default Btrfs layout, an additional Swap file inside the root subvolume is disabled because an active Swap file would prevent Disk Snapshots Manager from creating system recovery points. The dedicated installer-managed Swap partition does not have this conflict.

### Hibernation readiness

The **Hibernation** section reports suspend-to-disk as **Ready** only when all required parts agree:

- the kernel supports suspend-to-disk and firmware/lockdown permits it;
- a resume target is configured;
- the target resolves to a real, active Swap device;
- the target has enough capacity for the installed RAM (`ceil(RAM) + 1 GiB`).

A large Swap device alone is not proof that hibernation is configured, and unconfigured hibernation is treated as optional rather than an error. If a Swap file is the active resume target, resizing is locked because changing the file could change its physical resume offset.

## Memory Protection

The **Configuration** group always includes a **Memory Protection** tab backed by `anduinos-uresourced` and `/etc/uresourced.conf`. If `anduinos-uresourced` is not installed (for example, after manual removal or an interrupted upgrade), the tab explains that the recommended component is missing and provides a one-click **Install Memory Protection** button that opens a live progress dialog with an expandable **Advanced Output** log (authorized through `/usr/lib/anduinos-swapcontrol/helper install-memory-protection`) and automatically loads the controls once installed.

Leave **Prioritize resources needed by the desktop (recommended)** enabled for normal use. The setting applies to all graphical users and uses cgroup memory-reclamation protection and foreground CPU/I/O priority rather than statically locking RAM.

Expand **Advanced settings** to adjust **Desktop memory protection** (default `250 MiB`, subject to a shared 10% physical RAM budget), **Foreground application priority** (**Normal**, **Recommended**, or **Higher**), **Restore Recommended Settings**, or inspect **Advanced Output**. Select **Apply Settings** to authorize and save changes across restarts. See [Desktop Resource Protection](../../../Skills/System-Management/Desktop-Resource-Protection.md) for full details and troubleshooting.

## Run a memory stress test

The **Stress Test** page can place controlled pressure on memory and report how the configured virtual-memory stack responds. Save work before running it, close memory-sensitive applications, and stop the test if the desktop becomes unresponsive.

The test is a diagnostic tool, not a benchmark and not a reason to increase Swap automatically.

## Command-line checks

```bash title="Show active Swap devices"
swapon --show
```

```bash title="Show RAM and Swap use"
free -h
```

```bash title="Show Zram devices and swappiness"
zramctl
sysctl vm.swappiness
```

For the configuration layers, generated files (`/etc/default/anduinos-zram`, `/etc/default/anduinos-zswap`, `/etc/sysctl.d/90-anduinos-swapcontrol.conf`, `/etc/uresourced.conf`), and manual overrides, see [Swap Control Strategy](../../../Skills/System-Management/Swap-Control-Strategy.md).
