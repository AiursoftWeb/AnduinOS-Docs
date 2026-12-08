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
