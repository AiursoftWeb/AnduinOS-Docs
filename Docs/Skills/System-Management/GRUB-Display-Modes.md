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

## Encrypted UEFI disk unlock: automatic text fallback and manual controls

On encrypted UEFI installations using `anduinos-grub`, GRUB unlocks the LUKS2 root volume **before** reading `/boot/grub/grub.cfg`. Some older UEFI implementations (for example, legacy Intel Haswell laptops) report a GOP framebuffer that accepts GRUB `gfxterm` without error yet renders a black screen.

### Automatic recovery and boot-time controls

- **1-strike blank-screen watchdog:** Before entering the graphical unlock prompt, GRUB writes `anduinos_unlock_gfx_pending=1` to the ESP environment block and clears it to `0` once `cryptomount` succeeds. If the screen is blank and you power off or restart without unlocking, the next cold boot detects `anduinos_unlock_gfx_pending=1`, automatically switches to pure UEFI text-console mode (**Unlock disk (text mode fallback - graphics did not finish)**), persists `anduinos_unlock_mode=text`, and keeps the post-unlock GRUB menu on `console` (without loading the graphical theme) so kernel selection, snapshots, and dual-boot entries remain visible.
- **One-shot `Shift` hotkey:** Holding **Shift** during startup forces plain-text unlock for that boot only without modifying saved settings.
- **Safe `Switch back to graphical unlock`:** The text-mode unlock menu always includes a **Switch back to graphical unlock** entry. Selecting it leaves `anduinos_unlock_mode=text` untouched on disk until a graphical unlock actually succeeds—if graphics fail or you power cycle again, the next boot returns cleanly to text mode with no stuck state.
- **Keyboard layouts in text mode:** If a non-US unlock keyboard layout (`de`, `fr`, `gb`, or `it`) is configured, text mode still offers both the selected layout and a **firmware keyboard** fallback entry with inline US key-mapping hints (for example, French AZERTY `Q/A`, `W/Z`, `M` on `,`, and unshifted top-row digits).

### Desktop controls and unified state

- **Control Panel → Startup and Boot → Boot display** is the single editor for boot display settings. Saving **Text console (compatibility)** or any graphical mode updates `/etc/default/grub.d/99-anduinos-control-panel.cfg`, regenerates `/boot/grub/grub.cfg`, and mirrors `/boot/efi/EFI/AnduinOS/unlock-grubenv` (plus `/boot/efi/EFI/BOOT/unlock-grubenv` when present) in one step.
- **Driver Center → Disk Encryption → Boot unlock interface** shows the same effective read-only status (on encrypted installations only) with a **Change in Control Panel** button that opens **Control Panel → Startup and Boot** directly.
- **Out-of-band drift detection:** Both applications query a single shared state reader (`anduinos_secureboot.boot_chain.inspect_boot_display_state()`) that reconciles `/etc/default/grub(.d)` with `/boot/efi/EFI/AnduinOS/unlock-grubenv`. When a boot-time event changes ESP state outside Linux—either the 1-strike blank-screen watchdog switching to text mode, or selecting **Switch back to graphical unlock** in GRUB while saved GRUB settings still specify text mode—the actually effective ESP state takes precedence, and Control Panel displays a clear warning notice with **Apply** ready to persist or align both files in one click.

### Files created and advanced CLI management

| File path | Owner / Writer | Purpose |
| --- | --- | --- |
| `/boot/efi/EFI/AnduinOS/unlock-grubenv` | `anduinos-secureboot-toolkit` / pre-boot GRUB `save_env` | 1024-byte GRUB environment block storing `anduinos_unlock_mode` (`graphical` or `text`) and `anduinos_unlock_gfx_pending` (`0` or `1`). |
| `/boot/efi/EFI/BOOT/unlock-grubenv` | `anduinos-secureboot-toolkit` / Control Panel (`boot-settings-helper`) | Portable fallback copy mirrored whenever the boot chain is deployed or updated from Linux. Pre-boot GRUB updates only its active boot directory, so moving a drive to another machine that boots solely through `EFI/BOOT/BOOTX64.EFI` may trigger the 1-strike watchdog once on that host. |
| `/etc/default/grub.d/99-anduinos-control-panel.cfg` | Control Panel (`boot-settings-helper`) | Stores `GRUB_TERMINAL_OUTPUT="console"` or `GRUB_GFXMODE=...` for the post-unlock GRUB menu. |
| `/boot/grub/grub.cfg` | `update-grub` (`anduinos-grub` `00_header` patch) | Keeps the post-unlock menu on `console` (preserving any `serial` output) whenever pre-boot unlock ran in text mode (`anduinos_unlock_in_text=1` or `anduinos_unlock_mode=text`). |

Advanced users can inspect or reset the pre-boot unlock state directly from Linux or a Rescue Center shell without using the GUI:

```bash
# Inspect current pre-boot unlock state
sudo grub-editenv /boot/efi/EFI/AnduinOS/unlock-grubenv list

# Force text mode persistently (and mirror to portable fallback if present)
sudo grub-editenv /boot/efi/EFI/AnduinOS/unlock-grubenv set anduinos_unlock_mode=text anduinos_unlock_gfx_pending=0

# Reset back to default graphical unlock
sudo grub-editenv /boot/efi/EFI/AnduinOS/unlock-grubenv set anduinos_unlock_mode=graphical anduinos_unlock_gfx_pending=0
```

Existing installations upgrading from earlier AnduinOS 2.0/2.1 versions automatically receive a blank 1024-byte `unlock-grubenv` during `anduinos-grub` / `anduinos-secureboot-toolkit` deployment and remain on their existing graphical unlock mode unless the watchdog fires or you explicitly switch to text mode.
