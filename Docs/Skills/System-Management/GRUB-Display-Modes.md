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
- **Keyboard layouts in text mode:** If a non-US unlock keyboard layout (`de`, `fr`, `gb`, or `it`) is configured, text mode still offers both the selected layout and a **firmware keyboard** fallback entry with inline US key-mapping hints (for example, French AZERTY `Q/A`, `W/Z`, `M` on `,`, and unshifted top-row digits).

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
