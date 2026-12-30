# LUKS2 Disk Encryption Performance on SSD and NVMe

Starting with AnduinOS **2.0.8** and **2.1.2**, new LUKS2 encrypted installations targeting a non-rotational SSD or NVMe drive automatically enable `no-read-workqueue` and `no-write-workqueue` alongside `discard` (TRIM passthrough) in `/etc/crypttab`.

This removes `dm-crypt`'s default per-I/O kernel workqueue handoff, significantly reducing latency and unlocking higher random 4K read/write IOPS on modern NVMe and SATA SSDs while leaving spinning hard drives (`HDD`) and existing installations untouched.

## Why It Matters

By default, Linux's `dm-crypt` offloads encryption and decryption work to asynchronous kernel workqueue threads (`kcryptd` / `kcryptd_io`). On spinning hard drives that serialization is cheap compared to mechanical seek time, but on fast NVMe and SATA SSDs it adds unnecessary thread hops and lock contention that can cut 4K random IOPS to a fraction of the drive's native capability.

Setting `no-read-workqueue` and `no-write-workqueue` instructs `dm-crypt` to run crypto directly in the submitting I/O context instead of queueing through `kcryptd` threads.

## How AnduinOS Configures It

During a fresh encrypted installation, `anduinos-installer-beta` inspects `/sys/class/block/<disk>/queue/rotational` for the target root drive:

* **Non-rotational drives (`rotational == 0` — NVMe, SATA SSD, eMMC, virtio-blk):**
  * During installation, `cryptsetup open --type luks2 --allow-discards` is invoked with `--perf-no_read_workqueue --perf-no_write_workqueue` (deliberately **without** `--persistent`, so the LUKS2 header stays clean and portable).
  * The installed `/etc/crypttab` root entry is written as:

    ```text
    anduinos-root UUID=<LUKS UUID> none luks,discard,no-read-workqueue,no-write-workqueue,x-initrd.attach
    ```

* **Rotational drives (`rotational == 1` — spinning HDD) or unreadable sysfs:**
  * The installer fails safe and omits the workqueue-bypass options:

    ```text
    anduinos-root UUID=<LUKS UUID> none luks,discard,x-initrd.attach
    ```

* **Encrypted swap (`anduinos-swap`):** Keeps standard random-key swap options (`swap,cipher=aes-xts-plain64,size=512,discard`).

## Files Involved and Layering

| File / Component | Role |
| --- | --- |
| `/etc/crypttab` | Single editable source of truth for `anduinos-root` mount options (`luks,discard,no-read-workqueue,no-write-workqueue,x-initrd.attach` on SSD/NVMe). |
| `/usr/lib/dracut/modules.d/92anduinos-crypt/module-setup.sh` | Validates `anduinos-root` has `luks` and `x-initrd.attach` and copies the full entry verbatim into the initramfs `/etc/crypttab`. |
| `/boot/initrd.img-<kernel>` | Embeds the copied `/etc/crypttab` consumed by `systemd-cryptsetup` during early boot. |
| LUKS2 header (`cryptsetup luksDump`) | **Unmodified** — persistent workqueue flags are intentionally **not** baked into the LUKS2 metadata header, so editing `/etc/crypttab` and regenerating initramfs is always sufficient. |

## Inspecting Your Current System

Check whether your drive is non-rotational, inspect `/etc/crypttab` and the initramfs copy, and verify the live `dm-crypt` table:

```bash
# 1. Inspect the active /etc/crypttab entry
grep '^anduinos-root' /etc/crypttab

# 2. Confirm the options are embedded in your current initramfs
sudo lsinitrd -f /etc/crypttab "/boot/initrd.img-$(uname -r)" | grep '^anduinos-root'

# 3. Verify live kernel dm-crypt flags (look for allow_discards, no_read_workqueue, no_write_workqueue)
sudo dmsetup table anduinos-root

# 4. Check whether your underlying disk reports rotational == 0 (SSD/NVMe) or 1 (HDD)
lsblk -d -o NAME,ROTA,MODEL,TRAN
```

On an enabled SSD/NVMe system, `sudo dmsetup table anduinos-root` will include:

```text
allow_discards no_read_workqueue no_write_workqueue
```

## Opting In on an Existing Encrypted SSD / NVMe Installation

Existing encrypted installations are intentionally not modified automatically during APT upgrades. If your system is installed on an SSD or NVMe (`ROTA = 0`) and you want to enable the same tuning:

1. Edit `/etc/crypttab` as root and add `no-read-workqueue,no-write-workqueue` to the `anduinos-root` line:

   ```text
   anduinos-root UUID=<your-existing-UUID> none luks,discard,no-read-workqueue,no-write-workqueue,x-initrd.attach
   ```

   Keep your existing `UUID=<...>` and `luks,discard,x-initrd.attach` intact.

2. Rebuild the Dracut initramfs so early boot picks up the updated `/etc/crypttab`:

   ```bash
   sudo dracut --regenerate-all --force
   ```

3. Verify the initramfs entry before rebooting:

   ```bash
   sudo lsinitrd -f /etc/crypttab "/boot/initrd.img-$(uname -r)" | grep '^anduinos-root'
   ```

4. Reboot and verify `no_read_workqueue no_write_workqueue` appear in `sudo dmsetup table anduinos-root`.

## Reverting to Default `dm-crypt` Workqueues

To disable workqueue bypass at any time:

1. Remove `no-read-workqueue,no-write-workqueue` from the `anduinos-root` line in `/etc/crypttab`, leaving:

   ```text
   anduinos-root UUID=<your-existing-UUID> none luks,discard,x-initrd.attach
   ```

2. Regenerate the initramfs and reboot:

   ```bash
   sudo dracut --regenerate-all --force
   ```

## Boundaries and Trade-Offs

* **Hardware scope:** Only benefits non-rotational SSD/NVMe drives. On spinning hard drives (`rotational == 1`), bypassing `dm-crypt` workqueues offers little benefit and can harm desktop scheduling latency, which is why the installer skips it automatically.
* **Boot and recovery compatibility:** `anduinos-boot-tools` (`92anduinos-crypt`), `anduinos-recovery-env`, and `anduinos-rescue-center` all validate `{"luks", "x-initrd.attach"}` as a subset and preserve extended `/etc/crypttab` options verbatim.
* **Existing installations:** Upgrading packages via APT never edits `/etc/crypttab` behind your back; existing users opt in explicitly using the steps above.
* **Security posture:** `no-read-workqueue` and `no-write-workqueue` change only kernel I/O scheduling, not the AES-XTS-512 cipher, Argon2id keyslot parameters, or Secure Boot trust chain.

## Related Documentation

* [Why No Automatic Disk Decryption](Why-No-Automatic-Disk-Decryption.md)
* [System Tweaks and Sysctl](System-Tweaks-and-Sysctl.md)
* [GRUB Display Modes](GRUB-Display-Modes.md)
* [Recovery Environment](Recovery-Environment.md)
