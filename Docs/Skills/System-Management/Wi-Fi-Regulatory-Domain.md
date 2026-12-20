# Wi-Fi Regulatory Domain

AnduinOS configures the Linux kernel's Wi-Fi regulatory domain automatically through the independent package `anduinos-network-tweaks`, paired with a built-in management window at **Control Panel → Network and Internet → Wireless Region**.

Without a country regulatory domain set, the Linux kernel stays in the neutral world domain (`00`), which restricts 5 GHz and 6 GHz channels and transmit power. Setting the correct domain unlocks compliant regional channels without requiring a background daemon.

!!! info "GUI management vs. command-line administration"

    For everyday use, open **Control Panel → Network and Internet → Wireless Region** (see [Control Panel](../../Applications/System/Control-Panel/Control-Panel.md#wireless-region)). This page documents the exact files installed or generated, resolution rules, CLI diagnostics, manual overrides, and clean uninstallation for advanced users and system administrators.

## How automatic configuration works

`anduinos-network-tweaks` is purely event-driven and runs **no persistent daemon**:

1. **On adapter detection (`udev`):** when a wireless `ieee80211` PHY appears at boot or hotplug, `85-iw-regulatory.rules` starts `iw-set-regdomain.service`.
2. **On time zone or override change (`systemd.path`):** `iw-set-regdomain.path` watches `/etc/localtime` and `/etc/iw-regdomain` with kernel `inotify` and triggers `iw-set-regdomain.service` immediately when either file changes.
3. **Resolution order inside `/usr/lib/iw-set-regdomain`:**
   1. If `/etc/iw-regdomain` exists and defines a valid `COUNTRY=<CODE>` (`00` or an ISO 3166-1 alpha-2 code such as `US`, `CN`, `DE`, `JP`), apply that code directly (parsed line-by-line without shell evaluation).
   2. Otherwise, read the direct symlink target of `/etc/localtime` and look it up in `/usr/share/zoneinfo/zone.tab` (preserving cross-country symlinks such as `Europe/Bratislava → SK`).
   3. If the direct symlink is a legacy alias not listed in `zone.tab` (such as `Asia/Chongqing`), fall back to its canonical target (`Asia/Shanghai → CN`).
   4. If the machine has no wireless PHY under `/sys/class/ieee80211/*`, lacks `iw`, or uses a non-geographic time zone (`Etc/UTC`, `GMT`, etc.), exit `0` silently without modifying the kernel domain or leaving failed systemd units.

## Installed and generated files

| Path | Owner | Role |
| --- | --- | --- |
| `/usr/lib/iw-set-regdomain` | `anduinos-network-tweaks` | Executable helper that resolves the target country code and invokes `iw reg set`. |
| `/usr/lib/udev/rules.d/85-iw-regulatory.rules` | `anduinos-network-tweaks` | Triggers `iw-set-regdomain.service` on `SUBSYSTEM=="ieee80211"`, `ACTION=="add"`. |
| `/usr/lib/systemd/system/iw-set-regdomain.service` | `anduinos-network-tweaks` | Oneshot unit gated by `ConditionPathExistsGlob=/sys/class/ieee80211/*`. |
| `/usr/lib/systemd/system/iw-set-regdomain.path` | `anduinos-network-tweaks` | Enabled in `multi-user.target`; watches `/etc/localtime` and `/etc/iw-regdomain`. |
| `/usr/libexec/anduinos-control-panel/wireless-region-helper` | `anduinos-control-panel` | Restricted root helper invoked via `pkexec` (accepts only `set <CC|00>` and `auto`, refuses symlinks, writes atomically `0644` with `fsync`, and applies immediately). |
| `/usr/share/polkit-1/actions/com.anduinos.ControlPanel.policy` | `anduinos-control-panel` | Defines PolicyKit action `com.anduinos.ControlPanel.manage-wireless-region`. |
| `/etc/iw-regdomain` | Local administrator / Control Panel | **Generated only when a manual override is configured.** Contains `COUNTRY=<CODE>`. Preserved across package upgrades; removed when switching back to automatic mode. |

!!! warning "Do not edit files under `/usr/lib/`"

    Files under `/usr/lib/` are owned by APT packages and overwritten during upgrades. Put permanent manual overrides in `/etc/iw-regdomain` (or use Control Panel → **Wireless Region**).

## Inspecting status from the command line

Check the live kernel regulatory domain and see whether your adapter is firmware self-managed:

```bash
iw reg get
```

Check the watcher unit, last execution status, and service logs:

```bash
systemctl status iw-set-regdomain.path iw-set-regdomain.service
journalctl -b -u iw-set-regdomain.service --no-pager
```

Validate the shipped `udev` rule syntax:

```bash
udevadm verify /usr/lib/udev/rules.d/85-iw-regulatory.rules
```

Re-run resolution manually without rebooting:

```bash
sudo systemctl start iw-set-regdomain.service
```

### Firmware-managed adapters (`self-managed`)

Some modern Wi-Fi adapters—most notably Intel `iwlwifi` cards with Location Aware Regulatory (LAR)—determine their regulatory domain in hardware/firmware or from nearby 802.11d access-point beacons. In `iw reg get`, these appear alongside the `global` block:

```text
global
country CN: DFS-FCC
    ...

phy#0 (self-managed)
country US: DFS-UNSET
    ...
```

When a `self-managed` PHY is present:

- Updating `/etc/iw-regdomain` or running `iw reg set` still updates the kernel **`global`** domain (used by kernel-managed adapters, such as USB Wi-Fi dongles).
- The self-managed PHY itself may continue enforcing its hardware-detected region.
- **Control Panel → Wireless Region** detects `phy#N (self-managed)` entries and displays a **Firmware-managed Wi-Fi adapter** notice automatically.

## Managing overrides without the GUI

Set a fixed manual country code (takes effect immediately via `iw-set-regdomain.path`):

```bash
printf 'COUNTRY=JP\n' | sudo tee /etc/iw-regdomain >/dev/null
```

Lock the global domain to the neutral world domain (`00`):

```bash
printf 'COUNTRY=00\n' | sudo tee /etc/iw-regdomain >/dev/null
```

Remove the manual override and return to automatic time-zone mapping:

```bash
sudo rm -f /etc/iw-regdomain
sudo systemctl start iw-set-regdomain.service
```

Verify the active domain afterward with `iw reg get`.

## Uninstalling and verifying clean removal

`anduinos-network-tweaks` is recommended (`Recommends`), not required (`Depends`), by `anduinos-desktop` and `anduinos-control-panel`. You can remove it cleanly without affecting the desktop environment or Control Panel:

```bash
sudo apt remove anduinos-network-tweaks
```

If you previously created a manual override and want to remove that file as well:

```bash
sudo rm -f /etc/iw-regdomain
```

Verify the package and watcher unit are gone:

```bash
dpkg -l anduinos-network-tweaks 2>&1 || true
systemctl status iw-set-regdomain.path 2>&1 || true
```

To re-enable automatic configuration later—or on systems upgraded from AnduinOS 2.0.7 using `apt upgrade` (which does not pull newly added `Recommends` automatically)—install the package via APT or click **Install** in the inline banner inside **Control Panel → Network and Internet → Wireless Region**:

```bash
sudo apt install anduinos-network-tweaks
```
