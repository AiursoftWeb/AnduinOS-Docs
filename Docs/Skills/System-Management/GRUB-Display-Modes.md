# GRUB Display Modes

To choose the default operating system or make the menu visible, see [GRUB boot menu settings](./GRUB-Boot-Menu.md).

The GRUB screen appears before Linux starts, so its available resolutions come from the firmware and GRUB graphics drivers, not your desktop display settings. AnduinOS uses **Automatic** by default on both the Live ISO and an installed system. Automatic lets GRUB choose a supported mode; it does not promise the panel's native resolution.

After installation, open **Control Panel → Startup and Boot** to choose one of four modes:

| Mode | GRUB display setting | What to expect |
| --- | --- | --- |
| High resolution, if available | `GRUB_GFXMODE="<preferred>,auto"` | Sharper on supported firmware, but text may be very small on high-density displays. |
| Automatic (default) | `GRUB_GFXMODE="auto"` | GRUB chooses a supported graphical mode. This is the same default used by the Live ISO. |
| Large text | `GRUB_GFXMODE="1440x900,1280x800,1280x720,1024x768,auto"` | Tries lower resolutions first; the final `auto` fallback keeps the menu usable if none are offered. |
| Text console (compatibility) | `GRUB_TERMINAL_OUTPUT="console"` | Disables graphical `gfxterm` and renders a plain UEFI/BIOS text console. Recommended for older UEFI firmware that blanks out under graphical GRUB. |

These settings affect the **GRUB menu**, not the resolution of the desktop after Linux starts. The menu theme and its artwork are separate from the resolution choice.

## How the installed system is configured

`anduinos-grub-style` supplies `/etc/default/grub.d/20-anduinos-style.cfg`, which sets `GRUB_GFXMODE="auto"`. This package-owned file is the default. The Control Panel writes `/etc/default/grub.d/99-anduinos-control-panel.cfg` only when you save boot settings. GRUB reads the drop-ins in filename order, so the later `99-` file overrides the earlier `20-` default. A package update does not erase your Control Panel choice.

The Control Panel also saves the boot-menu timeout in its `99-` file and regenerates `/boot/grub/grub.cfg` by running `update-grub`. Do not edit that generated file directly. `GRUB_GFXPAYLOAD_LINUX="auto"` is a separate setting for the display mode handed to Linux; it does not force a GRUB menu resolution.

To inspect the source settings and the generated menu:

```bash
grep -HE '^GRUB_(GFXMODE|TERMINAL_OUTPUT)=' /etc/default/grub /etc/default/grub.d/*.cfg 2>/dev/null
grep -E 'set gfxmode=|terminal_output' /boot/grub/grub.cfg
```

If a locally managed drop-in later than `99-anduinos-control-panel.cfg` also sets `GRUB_GFXMODE` or `GRUB_TERMINAL_OUTPUT`, it can override the Control Panel. Remove or update that later setting before relying on the GUI again. For a safe reset, select **Automatic** in Control Panel; do not delete the whole `99-` file if it also contains your timeout choice.

## Encrypted UEFI disk unlock: display modes and text-console controls

On encrypted UEFI installations using `anduinos-grub`, GRUB unlocks the LUKS2 root volume **before** reading `/boot/grub/grub.cfg`.

### Boot-time display behavior and emergency text-console controls

- **1080p-capped graphical unlock with `auto` fallback:** Before initializing `gfxterm`, `anduinos-grub` sets `gfxmode=1920x1080,auto` (when not already set). This caps 4K and HiDPI screens at 1080p for crisp readability while automatically falling back to firmware native GOP (`auto`) on smaller or low-VRAM displays—and automatically dropping to the plain UEFI text console if `gfxterm` fails to initialize.
- **Zero ESP writes during boot:** Pre-boot GRUB treats `/boot/efi/EFI/AnduinOS/unlock-grubenv` strictly read-only (loading only the allowlisted `anduinos_unlock_mode` key) and never writes to the EFI System Partition during startup.
- **One-shot `Shift` / silent `Esc` text-console hotkeys:** If older UEFI firmware reports GOP success yet renders a blank graphical unlock screen, hold **Shift** during startup—or press **Esc** during the silent 1-second startup window (no on-screen prompt text is shown)—to force pure UEFI text-console unlock for that boot only. The post-unlock GRUB menu also stays on `console` (without loading the graphical theme) so kernel selection, snapshots, and dual-boot entries remain visible, and saved settings are left untouched.
- **Keyboard layouts in graphical and text mode:** On modern encrypted installations, pre-boot GRUB always uses the firmware's standard keyboard input while LUKS2 accepts your physical European/non-US Latin keyboard layout directly in one step via a dedicated keymap-equivalent LUKS2 keyslot (see below). Only unmigrated legacy installations that still carry a 6-argument ESP stub (`$5` layout parameter) show the legacy GRUB keyboard selector and firmware-keyboard fallback.

### Desktop control and single source of truth

- **Control Panel → Startup and Boot → Boot display** is the single place to view and change boot display settings.
- **On encrypted UEFI installations (`anduinos-grub`):** `/boot/efi/EFI/AnduinOS/unlock-grubenv` (mirrored to `/boot/efi/EFI/BOOT/unlock-grubenv` when present) is the sole source of truth for **text vs. graphical** mode, while `/etc/default/grub.d/99-anduinos-control-panel.cfg` stores only your graphical resolution preference (`High resolution`, `Automatic`, or `Large text`). Switching between **Text console (compatibility)** and your saved graphical mode updates `unlock-grubenv` directly without overwriting `GRUB_GFXMODE` or re-running `update-grub`.
- **On unencrypted installations:** `/etc/default/grub.d/99-anduinos-control-panel.cfg` is the sole source of truth and sets `GRUB_TERMINAL_OUTPUT="console"` when **Text console (compatibility)** is chosen.

### Files created and advanced CLI management

| File path | Owner / Writer | Purpose |
| --- | --- | --- |
| `/boot/efi/EFI/AnduinOS/unlock-grubenv` | `anduinos-secureboot-toolkit` / Control Panel (`boot-settings-helper`) | 1024-byte GRUB environment block storing `anduinos_unlock_mode` (`graphical` or `text`), read-only during boot. |
| `/boot/efi/EFI/BOOT/unlock-grubenv` | `anduinos-secureboot-toolkit` / Control Panel (`boot-settings-helper`) | Portable fallback copy mirrored whenever the boot chain is deployed or boot display settings are updated from Linux. |
| `/etc/default/grub.d/99-anduinos-control-panel.cfg` | Control Panel (`boot-settings-helper`) | Stores `GRUB_GFXMODE=...` for graphical menu resolution (and `GRUB_TERMINAL_OUTPUT="console"` on unencrypted systems only). |
| `/boot/grub/grub.cfg` | `update-grub` (`anduinos-grub` `00_header` patch) | Keeps the post-unlock menu on `console` (preserving any `serial` output) whenever pre-boot unlock ran in text mode (`anduinos_unlock_in_text=1` or `anduinos_unlock_mode=text`). |

Advanced users can inspect or update the persistent pre-boot unlock mode directly from Linux or a Rescue Center shell without using the GUI:

```bash
# Inspect current pre-boot unlock mode
sudo grub-editenv /boot/efi/EFI/AnduinOS/unlock-grubenv list

# Force text mode persistently (mirror to /boot/efi/EFI/BOOT/unlock-grubenv if present)
sudo grub-editenv /boot/efi/EFI/AnduinOS/unlock-grubenv set anduinos_unlock_mode=text

# Switch back to default graphical unlock
sudo grub-editenv /boot/efi/EFI/AnduinOS/unlock-grubenv set anduinos_unlock_mode=graphical
```

Existing installations upgrading from earlier AnduinOS 2.0/2.1 versions automatically receive a 1024-byte `unlock-grubenv` during `anduinos-grub` / `anduinos-secureboot-toolkit` deployment and remain on their existing graphical unlock mode unless you explicitly switch to text mode (or use the one-shot `Shift`/`Esc` hotkey for a single boot).

### Boot unlock keyboard layouts, LUKS2 token v2, and migration

Pre-boot UEFI firmware delivers raw US-101 scan codes to GRUB. Rather than loading fragile GRUB keyboard drivers that can misbehave on USB/laptop controllers, AnduinOS **2.0.8** and **2.1.2** solve non-US Latin keyboard unlock inside LUKS2 itself (`anduinos_secureboot.unlock_keymap` via `libxkbcommon.so.0`):

1. **Driverless US-101 key-position equivalence:** When your desktop or installer keyboard layout differs from US (for example German `de`, French `fr`, UK `gb`, Italian `it`, or variants such as `de(nodeadkeys)`), AnduinOS maps each ASCII character in your passphrase over the standard US-101 main typing area (`MAIN_KEYCODES`, deliberately excluding ISO keycode 94 `LSGT` because many UEFI firmwares drop HID `0x64`) to the exact US-101 string that firmware produces when you press your familiar physical keys. Typing your password naturally on your physical keyboard at the GRUB prompt unlocks the disk in one step—without switching layouts or loading pre-boot keyboard drivers.
2. **LUKS2 keyslot layout and `anduinos-credentials` token v2:** Credential roles are stored in LUKS2 token `0` (`type: "anduinos-credentials"`, `version: 2`) inside the LUKS2 header—never in the root filesystem—so Btrfs snapshot rollbacks can never revert password or keymap policy, and **no secret is ever stored in the token**:

   | LUKS2 Keyslot | Role | KDF / Parameters | Purpose |
   | --- | --- | --- | --- |
   | Slot `0` | `password` | `Argon2id` (`65536 KiB` / 64 MiB, `parallel=1`, `iter-time=1000`) | Literal user passphrase (works from US keyboards, desktop verification, and Recovery Environment). |
   | Slot `1` | `recovery` | `Argon2id` (`65536 KiB`, `parallel=1`, `iter-time=1000`) | 48-character emergency recovery key (`recovery_format`: `"alpha48"` on fresh installs/rotations, `"hex48"` on legacy installs). |
   | Slot `2` | `machine` | Internal machine key (`/etc/anduinos-luks/machine.key`) | Read-only internal startup key; never rotated by desktop credential operations. |
   | Slot `3` (optional) | `password_keymap` | `Argon2id` (`65536 KiB` / 64 MiB, `parallel=1`, `iter-time=1000`) | Populated automatically whenever the active XKB layout maps the passphrase to a different US-101 key sequence. Uses the exact same `HUMAN_PBKDF` Argon2id parameters as slot `0` with zero downgrade in brute-force resistance. |

   Token `0` records `keyslots`, `roles`, `keymap_layout` (formatted as `layout` or `layout(variant)`), `recovery_format` (`"alpha48"` or `"hex48"`), and `pending` (for crash-safe prepare/promote credential replacement).

3. **Layout-invariant `alpha48` recovery key:** Fresh installations and recovery-key rotations generate a 48-character key drawn from the 17-letter alphabet `bcdefghjknprstuvx` (`log2(17^48)` ≈ 196.2 bits of entropy, exceeding 192 bits). Every character in this alphabet sits on the identical unshifted physical key across all 24 default Latin/European/Turkish/Japanese/Korean XKB layouts (excluding `a/q/w/z/y/m` swaps, Turkish dotless `i`, visually ambiguous `l/o`, AZERTY shifted digits, and `-`), so the emergency key can always be typed directly at boot without lookup tables. Legacy 48-character hexadecimal (`hex48`) recovery keys remain accepted during recovery and migration.
4. **GNOME `input-sources` handoff and validation:** When managing credentials in **Driver Center → Disk Encryption**, the UI inspects GNOME's `org.gnome.desktop.input-sources` GSettings (`mru-sources` intersected with active `sources`, falling back to `sources`, accepting both GNOME `layout+variant` and XKB `layout(variant)` syntax) and falls back to `/etc/default/keyboard` (`XKBLAYOUT` / `XKBVARIANT`). Passphrases must use printable ASCII characters (`0x20`–`0x7E`, 8–128 characters); if an active non-Latin layout or unmappable character is detected, both the installer and Driver Center block submission with an explicit error rather than enrolling an untypable slot.
5. **Password-preserving migration and atomic ESP `$5` cleanup:** Existing encrypted installations that still carry a legacy 6-argument ESP stub (`anduinos_unlock <uuid> <prefix> <outer> <recovery> <lang>`, where `$5` is a 2-letter layout code) can migrate in one step from **Driver Center → Disk Encryption** without changing their disk password. `/usr/libexec/anduinos-driver-center/driver-helper` (`migrate-keymap`) verifies the current password and machine key, upgrades token `0` to `version: 2`, provisions slot `3` (`password_keymap`) if the layout differs from US, and invokes `clear_legacy_unlock_keyboard()` in `anduinos-secureboot-toolkit` to atomically strip `$5` from `/boot/efi/EFI/AnduinOS/grub.cfg` (and `/boot/efi/EFI/BOOT/grub.cfg` when mirrored) while holding exclusive `flock` locks on the Secure Boot lock and `/var/lib/dpkg/{lock-frontend,lock}` after verifying the signed `grub*.efi` binary.

```bash
# Inspect LUKS2 token v2 metadata and active keyslots (replace with your LUKS2 partition)
sudo cryptsetup luksDump --dump-json-metadata /dev/nvme0n1p3 | python3 -m json.tool

# Check whether your ESP stub still carries a legacy 6th token ($5 keyboard argument)
sudo head -n 1 /boot/efi/EFI/AnduinOS/grub.cfg

# Inspect GNOME desktop keyboard input sources used by Driver Center
gsettings get org.gnome.desktop.input-sources sources
gsettings get org.gnome.desktop.input-sources mru-sources
```
