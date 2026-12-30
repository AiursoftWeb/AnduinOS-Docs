# Why AnduinOS Does Not Offer Passwordless Automatic Disk Decryption

When you enable **Disk Encryption (LUKS2)** in AnduinOS 2 Pro, the system intentionally asks for your disk password (or emergency recovery key) once at boot before loading the operating system. AnduinOS does **not** offer Windows BitLocker-style passwordless TPM 2.0 automatic decryption.

This is a deliberate security architecture choice—not an oversight. This page explains how AnduinOS full-disk encryption works, why bolting passwordless TPM auto-unlock onto a traditional writable Linux distribution creates a fragile "whack-a-mole" defense, how macOS, Android, and Windows approach the problem differently, and what this means in practice for everyday computers and Kiosk appliances.

## How AnduinOS Full-Disk Encryption Works Today

On an encrypted AnduinOS 2 Pro installation, the **entire root filesystem—including `/boot`, the Linux kernel, `initrd`, `/etc`, and `/home` (on Btrfs)—lives inside a single LUKS2 container**:

1. At power-on, the MOK-signed `anduinos-grub` EFI image prompts you once for your disk password (or emergency recovery key) using a graphical or text pre-boot unlock screen.
2. Once you authenticate, GRUB decrypts the LUKS2 root volume to read `/boot/grub/grub.cfg`, the kernel, and the initramfs.
3. To avoid asking for your password a second time, GRUB passes an internal 64-byte machine credential stored inside the encrypted root (`/etc/anduinos-luks/machine.key`) into RAM via `initrd newc:/anduinos-unlock.key`, which `92anduinos-crypt` hands off to `systemd-cryptsetup` and immediately erases before switching to the desktop.

Because **you** authenticate with your passphrase before the disk is unlocked, the cryptographic boundary sits at the very front of the boot process:

- If a powered-off laptop is stolen or someone removes the SSD, **not even `/boot`, `/etc/NetworkManager/` Wi-Fi credentials, system configurations, or installed applications are readable**.
- Nobody can tamper offline with your kernel, initramfs, GRUB menu, or login manager to plant a keylogger.

## Why Adding Passwordless TPM Auto-Unlock to This Model Is Dangerous

Passwordless TPM auto-unlock flips the threat model completely: **the computer unlocks the encrypted disk before the person sitting at the keyboard has proven who they are.**

In an architecture where GRUB decrypts the entire root filesystem (including `/boot/grub/grub.cfg`), unlocking the disk automatically via TPM before showing a menu opens four major attack paths at once:

1. **Unsigned ESP configuration tampering:** The EFI System Partition (ESP) is unencrypted FAT32. If TPM sealing only binds Secure Boot state (`PCR 7`) and `grubx64.efi` executes an unsigned `grub.cfg` on the ESP, an attacker with physical access can edit the ESP script to make the signed GRUB binary unseal the TPM key and expose `/etc/anduinos-luks/machine.key`.
2. **GRUB menu editing and command shell:** Because the root volume is already decrypted before the menu is drawn, any way to edit a kernel command line (for example pressing `e` to append `init=/bin/sh` or `rd.break`) or drop into a `grub>` shell hands plaintext disk access straight to the attacker.
3. **Recovery Environment and single-user modes:** With passphrase unlock, passing `machine.key` into the Recovery Environment is safe because the owner just entered the disk password. With passwordless TPM unlock, booting into a recovery entry or single-user mode without re-authenticating would hand an unlocked root shell directly to anyone at the keyboard.
4. **Initramfs emergency shells (`rd.shell`):** If a boot failure—natural or induced by unplugging a peripheral or mashing keys—drops Dracut into an emergency initramfs shell after the key has been staged or the root device opened, an attacker again gets unrestricted access before reaching the login screen.

### The `PCR > 7` Chicken-and-Egg Problem

Even if you harden GRUB by stripping its interactive shell and menu editor, measuring `/boot/grub/grub.cfg` and the kernel command line into `PCR 8` / `PCR 9` cannot protect the unlock step when `/boot` itself is inside the LUKS2 volume: **GRUB has to decrypt the disk *before* it can read the kernel and configuration it would want to measure.**

As a result, passwordless TPM auto-unlock on a traditional writable Linux distribution forces your security perimeter to retreat from **cryptographic pre-boot authentication** all the way back to **the lock screen**, while requiring endless whack-a-mole hardening across GRUB, ESP files, recovery entries, kernel parameters, initramfs error paths, USB/DMA drivers, and display managers.

## How macOS, Android, and Windows Solve This Differently

People often compare Linux disk encryption to macOS, Android, or Windows. Each of those platforms relies on architectural assumptions that differ fundamentally from a traditional writable `apt`-based Linux desktop:

| Platform | Why Its Boot Unlock Works That Way | Where the Real Boundary Sits |
| :--- | :--- | :--- |
| **macOS (FileVault)** | Splits storage into a **read-only, cryptographically signed Sealed System Volume (SSV)** + `Preboot` and a separate encrypted **Data volume**. Because the OS itself is immutable and verified block-by-block with Apple's signature, macOS can safely boot the full kernel, display/Bluetooth drivers, and native login screen *without* decrypting user data. | **Still requires your password at cold boot**—entering your password at the login screen unlocks the Data volume via the Secure Enclave. It is not passwordless auto-decryption. |
| **Android (AVB + FBE)** | Uses an **immutable, `dm-verity`-verified system partition** (Android Verified Boot) plus File-Based Encryption (Direct Boot). The OS boots to the lock screen safely, while credential-encrypted user data stays locked until you enter your PIN/passcode. | **Still requires your PIN/password after reboot** before user apps and personal data are decrypted. |
| **Windows (BitLocker + TPM)** | Microsoft vertically controls the entire closed boot chain: signed UEFI boot manager (`bootmgfw.efi` with no interactive shell or `e` editor), signed kernel loader, no unauthenticated `initrd` shell, and WinRE forces the 48-digit BitLocker recovery key before touching an encrypted OS volume. | Even with full vertical control, passwordless TPM-only BitLocker remains vulnerable to physical bus sniffing (SPI/LPC TPM sniffing) and DMA attacks—which is why Microsoft recommends **TPM + Startup PIN** for high-security environments. |
| **AnduinOS 2 Pro (LUKS2)** | Writable `apt`-based Linux distribution where system configuration (`/etc`, `/var`) and personal files share a single LUKS2 container so offline tampering and credential leaks are prevented without sacrificing a standard modifiable Linux desktop. | **Requires your disk password once at boot**—keeping the defense strictly at the outermost cryptographic boundary with zero hidden backdoors. |

!!! note "Why traditional `apt` Linux cannot simply copy macOS/Android"
    On macOS and Android, the system partition is immutable and signed, so tampering is blocked by signatures rather than encryption. On a standard modifiable Linux desktop using `apt`, system files are writable and sensitive state (such as `/etc/NetworkManager/` Wi-Fi credentials, service configurations, and container/database volumes) also lives under `/`. Encrypting the whole disk behind a boot password protects all of it cleanly without turning AnduinOS into a locked-down immutable OS.

## Practical Guidance by Use Case

- **Everyday laptops, workstations, and travel machines:** Full-disk encryption with a strong boot password is the recommended setup. You enter the password once at cold boot, and your disk stays unreadable whenever the machine is powered off.
- **Staff-attended kiosks or public terminals (powered on by an operator each morning):** Pairing full-disk encryption with Kiosk Mode works well—an operator enters the disk password once at opening time, and the machine stays locked down all day while remaining encrypted if stolen overnight.
- **Unattended, power-cut-resilient appliances (24/7 digital signage, live TV boxes, headless dashboards):** Do **not** enable passphrase-based full-disk encryption on machines that must automatically reboot into a display after a power outage, because they will pause at the boot unlock screen until someone attaches a keyboard. Instead, secure physical access, set a BIOS/UEFI password disabling USB boot, and store only least-privilege credentials on the appliance.

## What About the Future?

A genuinely trustworthy passwordless TPM unlock on Linux requires a different boot architecture—such as a **signed Unified Kernel Image (UKI)** with `rd.shell=0 rd.emergency=halt` baked into the signed command line, delayed decryption inside the initramfs bound to a signed PCR policy, and recovery environments strictly isolated from automatic key release. Until a future major generation adopts an immutable, end-to-end signed boot chain, AnduinOS 2 Pro chooses honest, verifiable passphrase protection over "security theater" automatic decryption.

## Related Documentation

- [AnduinOS Pro](../../AnduinOS-Pro.md)
- [LUKS2 Disk Encryption Performance](LUKS2-Disk-Encryption-Performance.md)
- [Recovery Environment](Recovery-Environment.md)
- [Boot Stack and Signing Architecture](../../Install/Secure-Boot-Signing-Architecture.md)
