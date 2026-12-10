# GRUB boot menu: default operating system and display

Use **Control Panel → Startup and Boot** to choose which operating system starts automatically, configure how long the GRUB menu waits, and inspect the effective boot policy for your machine. These instructions apply to the AnduinOS 2 Control Panel; update through the normal system updater if your installed version lacks the default-system selector or **Automatic** wait policy.

## Choose Windows or AnduinOS by default

1. Open **Startup and Boot** and authenticate if requested to read the boot menu.
2. In **Default operating system**, select an available entry such as Windows Boot Manager or AnduinOS. **Current setting (unchanged)** preserves your existing choice.
3. Choose **Boot menu wait time**:
   - **Automatic** (recommended default) adapts to the actual boot menu and storage capabilities:
     - **Single system, boot failure detection available** (for example, `/boot/grub` on unencrypted ext4): waits **3 seconds** with the menu **Hidden** (press `Esc` or hold `Shift` during startup to open it).
     - **Single system, boot failure detection unavailable** (for example, `/boot/grub` on Btrfs, LUKS encrypted storage, or LVM): waits **3 seconds** with the menu **Visible**, so kernels, recovery mode, and snapshots remain reachable without relying on GRUB environment writes.
     - **Multiple operating systems detected**: waits **10 seconds** with the menu **Visible**.
   - **0–30 seconds** or **Wait indefinitely** applies your explicit normal-startup wait time directly, including **0 seconds** on dual-boot machines if you want to skip the GRUB menu on normal startups.
4. Check **System information** directly below the selector to confirm **Operating systems**, **Boot failure detection**, **Effective boot menu timeout**, and **Menu visibility** before saving. If `/boot/grub/grub.cfg` has unapplied disk edits or third-party timeout overrides, Control Panel reports **Unknown** or **Externally managed** instead of guessing.
5. Select **Apply**, authenticate, and wait for successful completion.
6. Save your work and restart.

This changes the default GRUB entry, not the visual ordering of every menu entry or the motherboard's UEFI boot-device order. If the computer goes straight into Windows without opening GRUB, select the AnduinOS boot entry in UEFI firmware first. See [dual boot](../../Install/Dual-Boot-With-Windows.md).

The Control Panel regenerates `/boot/grub/grub.cfg` automatically when you select **Apply**. Normal boot menu wait time and interrupted-startup recovery are separate policies: choosing **0 seconds** skips the menu on normal boots without setting `GRUB_RECORDFAIL_TIMEOUT=0`. When boot failure detection is available and an interrupted startup is recorded, GRUB displays the recovery menu for **30 seconds** by default. When experimental graphics options in Driver Center declare a boot safety constraint, GRUB enforces a visible menu for at least **5 seconds** (without shortening **Wait indefinitely**).

When supported by firmware and `systemd-logind`, **Next startup** at the bottom of **Startup and Boot** also provides one-time restart actions:

- **Restart to Boot Loader Menu** requests the boot loader menu once on the next restart.
- **Restart to UEFI Firmware Settings** opens the motherboard's UEFI firmware setup on the next restart. Firmware settings do not open the GRUB recovery menu or Btrfs snapshot list.

## Make a hidden GRUB menu visible

In **Control Panel → Startup and Boot**, choose a nonzero explicit wait time (such as **5 seconds** or **10 seconds**) or **Wait indefinitely**, then select **Apply**. Explicit nonzero choices in Control Panel automatically show the menu (`GRUB_TIMEOUT_STYLE=menu`).

If a custom local drop-in still overrides timeout or menu visibility, inspect the active configuration files in load order:

```bash
grep -nE '^[[:space:]]*(export[[:space:]]+)?(ANDUINOS_BOOT_[A-Z_]+|GRUB_(TIMEOUT|TIMEOUT_STYLE|RECORDFAIL_TIMEOUT))=' /etc/default/grub /etc/default/grub.d/*.cfg
```

Later drop-in files in `/etc/default/grub.d/` override earlier files and `/etc/default/grub`. Control Panel writes `/etc/default/grub.d/99-anduinos-control-panel.cfg`. If you previously added a later `99-local-*.cfg` override or custom `/etc/grub.d/` timeout script, **System information** may report **Externally managed** until you remove that local override and run:

```bash
sudo update-grub
```

If `sudo update-grub` reports an error, fix the configuration before restarting.

## Windows is missing from the selector

The selector lists operating systems present in the generated GRUB menu. Extra Linux kernels, recovery entries, Btrfs snapshots, and UEFI firmware setup entries are not counted as separate operating systems. Confirm Windows still boots from the firmware boot menu, then consult the [dual-boot guide](../../Install/Dual-Boot-With-Windows.md) for discovery and installation prerequisites. An encrypted or unavailable Windows volume, a different firmware boot mode, or disabled OS discovery requires diagnosis rather than a fabricated menu entry.

If Control Panel cannot read `/boot/grub/grub.cfg` yet, complete authentication or select **Retry**. Reopen the dialog after repairing or regenerating the boot menu. Do not delete recovery entries or replace AnduinOS boot packages to make the list shorter.

## Change text size and preserve recovery

Use **Display mode → Large text mode** for an unreadably small menu. **Automatic** lets firmware and GRUB choose a mode. See [GRUB Display Modes](./GRUB-Display-Modes.md) for details.

Do not edit `/boot/grub/grub.cfg` directly: it is generated and subsequent updates replace it. Avoid third-party menu rewriters that replace AnduinOS boot policy or recovery hooks. A pending snapshot rollback may deliberately request a recovery boot; allow that operation to finish before changing boot defaults. For a damaged bootloader, use the [boot-stack recovery guidance](../../Install/Secure-Boot-Signing-Architecture.md), which is a different task from changing menu preferences.

## How the boot policy works

On systems running `anduinos-grub`, `/usr/lib/python3/dist-packages/anduinos_boot_policy.py` is the single authoritative resolver for boot menu timeout and recovery behavior. Instead of letting individual `/etc/grub.d/*` scripts overwrite `timeout` after the fact, `grub-mkconfig` runs all generators first, inspects the actually generated menu entries and the backing storage of `/boot/grub`, resolves the policy block inside `00_header`, validates the file with `grub-script-check`, and replaces `/boot/grub/grub.cfg` atomically.

### Decision priority

The resolver evaluates policy inputs in strict priority order:

| Priority | Condition | Effective timeout | Menu visibility | Notes |
| --- | --- | --- | --- | --- |
| 1 | Interrupted startup detected (`recordfail=1` in `grubenv`) | `30s` (or `GRUB_RECORDFAIL_TIMEOUT`, never `0`) | Visible | Checked dynamically by GRUB at boot; never disabled by setting normal timeout to `0`. |
| 2 | Declarative safety constraint (e.g. Driver Center) | At least `ANDUINOS_BOOT_SAFETY_MIN_TIMEOUT` (default `5s`) | Visible | Raises shorter explicit or automatic timeouts; **never shortens Wait indefinitely (`-1`)**. |
| 3 | Explicit user choice (`0–300s` or `Wait indefinitely`) | User value (`0`–`300` or `-1`) | Hidden if `0`, otherwise Visible | Explicit `0` skips the menu even on dual-boot hosts. |
| 4 | Upgraded ambiguous `0s` setting (`legacy-pending`) | Preserves pre-upgrade behavior (`10s` multi-OS, `5s` legacy display compatibility, or `0s`) | Matches pre-upgrade | Cleared as soon as you confirm any choice in Control Panel. |
| 5 | `Automatic` | `10s` (multi-OS) or `3s` (single OS) | Visible (multi-OS or read-only storage) / Hidden (single OS with writable `grubenv`) | Adapts automatically as operating systems are added or removed. |

### Storage and capability matrix

GRUB cannot write `grubenv` on copy-on-write or stacked read-only storage abstractions (`btrfs`, `cryptodisk`, `diskfilter`, `lvm`, `zfs`). AnduinOS models storage capability separately from boot failure instead of forcing a 30-second penalty on healthy Btrfs or LUKS2 systems:

| `/boot/grub` storage | Boot failure detection (`recordfail`) | `Automatic` (single OS) | `Automatic` (multi-OS) | Explicit `0 seconds` |
| --- | --- | --- | --- | --- |
| Unencrypted `ext4` | Available (`healthy` / `failed`) | `3s` Hidden (`30s` Visible if `recordfail=1`) | `10s` Visible (`30s` if `recordfail=1`) | `0s` Hidden (`30s` if `recordfail=1`) |
| `Btrfs`, `LUKS2` (`cryptodisk`), `LVM`, `ZFS` | Unavailable (`unknown`; GRUB does not call `save_env recordfail`) | `3s` Visible | `10s` Visible | `0s` Hidden |

### How the configuration layers work

`grub-mkconfig` reads `/etc/default/grub` followed by `/etc/default/grub.d/*.cfg` in lexicographic order. Later drop-in files override earlier ones:

| Layer | File | Managed by | Purpose |
| --- | --- | --- | --- |
| ⑤ Local override | `/etc/default/grub.d/99-local-*.cfg` or custom `/etc/grub.d/*` | Administrator | Custom rules; arbitrary shell logic or unguarded timeout scripts switch reporting to **Externally managed**. |
| ④ User intent | `/etc/default/grub.d/99-anduinos-control-panel.cfg` | `anduinos-control-panel` | Stores chosen timeout policy, display mode, and default OS. |
| ③ Safety floor | `/etc/default/grub.d/99-anduinos-intel-graphics.cfg` | `anduinos-driver-center` | Declares `ANDUINOS_BOOT_SAFETY_MIN_TIMEOUT=5` and `ANDUINOS_BOOT_SAFETY_REQUIRE_MENU=true` when experimental graphics options are active. |
| ② Factory baseline | `/etc/default/grub` | `anduinos-grub` template | Sets `ANDUINOS_BOOT_TIMEOUT_POLICY=automatic` (untouched stock Ubuntu `0`/`hidden` baselines also map to `Automatic`). |
| ① Final resolver | `### BEGIN ANDUINOS_BOOT_POLICY ###` in `/boot/grub/grub.cfg` | `anduinos_boot_policy.py` | Emits the authoritative runtime GRUB block inside `00_header` from actual menu entries and storage capabilities. |

```text
⑤  99-local-*.cfg / custom /etc/grub.d/*   ← local admin overrides (may trigger Externally managed)
    ↑
④  99-anduinos-control-panel.cfg           ← user choice from Control Panel
    ↑
③  99-anduinos-intel-graphics.cfg          ← Driver Center declarative safety floor (min 5s, visible)
    ↑
②  /etc/default/grub                       ← factory baseline: ANDUINOS_BOOT_TIMEOUT_POLICY=automatic
    ↑
①  anduinos_boot_policy.py                 ← finalizes 00_header policy block during grub-mkconfig
```

## Inspecting and troubleshooting boot policy

Run the built-in inspector to see requested configuration, storage capabilities, `recordfail` state, and the effective policy reported to Control Panel:

```bash title="Inspect complete boot policy state (JSON)"
sudo python3 -m anduinos_boot_policy inspect
```

```bash title="Check grub.cfg permissions (must be 600)"
sudo stat -c '%a %n' /boot/grub/grub.cfg
```

```bash title="Check grubenv for an active recordfail flag (ext4 hosts)"
sudo grub-editenv /boot/grub/grubenv list
```

The `grub_cfg_status` field explains why **System information** displays a given state:

| Status | Meaning | How to resolve |
| --- | --- | --- |
| `synced` | `/etc/default/grub*` and `/boot/grub/grub.cfg` match. | Normal state; no action required. |
| `stale` | Config files on disk were edited without regenerating `grub.cfg`. | Run `sudo update-grub` or click **Apply** in Control Panel. |
| `externally_managed` | Running Ubuntu upstream GRUB (without `anduinos-grub`), custom shell logic in `/etc/default/grub*`, legacy knobs (`GRUB_HIDDEN_TIMEOUT` / `GRUB_BUTTON_CMOS_ADDRESS`), or an unguarded timeout override in `/etc/grub.d/*`. | Either switch to `anduinos-grub` via Driver Center (if on Ubuntu upstream GRUB) or remove the custom override and run `sudo update-grub`. |
| `unreadable` | `/boot/grub/grub.cfg` is missing or unreadable. | Regenerate the menu with `sudo update-grub` after checking `/boot` mount status. |

## Undoing changes and switching bootloaders

### Factory reset to Automatic

Because Control Panel stores all preferences in a single drop-in file, removing it and regenerating GRUB restores factory **Automatic** policy without reinstalling any package:

```bash title="Reset Control Panel boot preferences to Automatic"
sudo rm -f /etc/default/grub.d/99-anduinos-control-panel.cfg
sudo update-grub
```

### Removing Control Panel

Uninstalling `anduinos-control-panel` leaves `/etc/default/grub.d/99-anduinos-control-panel.cfg` in place so your existing boot timeout and default OS continue working. Remove that file and run `sudo update-grub` if you also want to clear saved preferences.

### Switching between `anduinos-grub` and Ubuntu upstream GRUB

AnduinOS supports both `anduinos-grub` (default on new installations and opted-in hosts) and Ubuntu upstream GRUB (legacy upgraded hosts that have not switched in Secure Boot Status):

- On Ubuntu upstream GRUB, routine `apt upgrade` never forces a bootloader replacement. Control Panel still applies safe standard `GRUB_TIMEOUT` / `GRUB_TIMEOUT_STYLE` fallbacks and invites UEFI users to switch to `anduinos-grub` via **Driver Center → Secure Boot Status**.
- When you install or switch to `anduinos-grub`, its package post-install hook runs `anduinos_boot_policy migrate-system` and refreshes GRUB with `ANDUINOS_OS_PROBER_CACHE_ONLY=1`. Installer-generated timeout overrides (`11_anduinos_display`, `42_anduinos_windows`, `43_anduinos_linux`) are wrapped behind a runtime check on `/usr/lib/python3/dist-packages/anduinos_boot_policy.py` rather than deleted, so switching back to Ubuntu upstream GRUB automatically restores its fallback behavior.

<details markdown="1">
<summary>Advanced: environment variables, UEFI 0-second boot internals, and cache-only refreshes</summary>

### Environment variable reference

| Variable | Values | Purpose |
| --- | --- | --- |
| `ANDUINOS_BOOT_TIMEOUT_POLICY` | `automatic`, `explicit`, `indefinite`, `legacy-pending` | Declares normal-boot timeout intent. Manually adding `GRUB_TIMEOUT=` in `/etc/default/grub` overrides the factory `automatic` baseline. |
| `ANDUINOS_BOOT_LEGACY_EFFECTIVE_TIMEOUT` | integer `>= 0` | Preserves pre-upgrade effective timeout during `legacy-pending`. |
| `ANDUINOS_BOOT_LEGACY_EFFECTIVE_STYLE` | `menu`, `hidden` | Preserves pre-upgrade menu style during `legacy-pending`. |
| `ANDUINOS_BOOT_SAFETY_MIN_TIMEOUT` | integer `>= 0` | Declarative minimum normal-boot timeout floor (never shortens `-1`). |
| `ANDUINOS_BOOT_SAFETY_REQUIRE_MENU` | `true`/`1`/`yes` or `false`/`0`/`no` | Declarative requirement to display the GRUB menu. |
| `ANDUINOS_OS_PROBER_CACHE_ONLY` | `1` | Replays existing `30_os-prober` entries from `ANDUINOS_PREVIOUS_GRUB_CFG` without running `os-prober` or mounting foreign disks (used during package upgrades and Btrfs snapshot updates). |
| `ANDUINOS_PREVIOUS_GRUB_CFG` | file path | Source `grub.cfg` used by `30_os-prober` during cache-only replay. |
| `ANDUINOS_GRUBDIR` | directory path | Optional override for the directory probed by `grub-probe` during `grub-mkconfig` (defaults to the parent directory of `-o <grub.cfg>`, or `/boot/grub`). |
| `GRUB_TIMEOUT` / `GRUB_TIMEOUT_STYLE` | `-1` or `>= 0` / `menu`, `hidden`, `countdown` | Standard GRUB variables; `-1` maps to `indefinite`, `>= 0` maps to `explicit`. |
| `GRUB_RECORDFAIL_TIMEOUT` | `-1` or `>= 1` | Recovery timeout when `recordfail=1` (`0` is normalized back to `30`). |

### Why explicit 0 seconds emits `timeout_style=menu`

Ubuntu's GRUB `normal.mod` (`grub_show_menu`) includes a patch that forces `timeout=3` whenever `timeout_style` is `hidden` or `countdown` and `timeout=0` on terminals without `getkeystatus` (standard UEFI consoles and serial terminals). Emitting `timeout_style=menu` with `timeout=0` instead triggers GNU GRUB's native early exit (`if (timeout == 0) { *auto_boot = 1; return default_entry; }`) before the menu is drawn, producing a genuine zero-second boot with no menu flash while Control Panel reports **Menu visibility: Hidden**.

### Cache-only `os-prober` replay

When `ANDUINOS_OS_PROBER_CACHE_ONLY=1` is set (such as during `anduinos-grub` upgrades or Btrfs snapshot menu refreshes), `30_os-prober` calls `python3 -m anduinos_boot_policy replay-cached-os-prober` to copy previously discovered foreign-OS entries verbatim without mounting other operating systems' partitions. To re-scan disks for newly installed operating systems, run a normal `sudo update-grub`.

</details>

## Quick reference

```bash
# Inspect effective boot policy, capabilities, and status
sudo python3 -m anduinos_boot_policy inspect

# Show active GRUB timeout / policy settings in load order
grep -nE '^[[:space:]]*(export[[:space:]]+)?(ANDUINOS_BOOT_[A-Z_]+|GRUB_(TIMEOUT|TIMEOUT_STYLE|RECORDFAIL_TIMEOUT|DEFAULT))=' \
  /etc/default/grub /etc/default/grub.d/*.cfg

# Verify grub.cfg mode (must be 600) and grubenv state (ext4)
sudo stat -c '%a %n' /boot/grub/grub.cfg
sudo grub-editenv /boot/grub/grubenv list

# Regenerate grub.cfg (full scan vs cache-only)
sudo update-grub
sudo ANDUINOS_OS_PROBER_CACHE_ONLY=1 update-grub

# Factory reset Control Panel boot settings back to Automatic
sudo rm -f /etc/default/grub.d/99-anduinos-control-panel.cfg
sudo update-grub
```
