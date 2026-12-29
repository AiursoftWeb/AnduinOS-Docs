# Use Yubikey To Unlock LUKS

If you have a LUKS-encrypted root partition on AnduinOS, you can configure it to unlock at boot by touching a FIDO2 YubiKey.

!!! warning "Backup & Encryption Handoff Notice"

    AnduinOS 2 already uses `dracut` by default. On AnduinOS 2 Pro systems with Full-Disk Encryption, `/etc/crypttab` must keep the `none` key field and `x-initrd.attach` option so `92anduinos-crypt` continues to work. Modifying boot components carries risks — back up important data before proceeding.

## 1. Enroll YubiKey and Update Dracut

Run the script below to enroll your YubiKey with `systemd-cryptenroll`, append `fido2-device=auto` to the existing `/etc/crypttab` entry without overwriting `none` or `x-initrd.attach`, and rebuild all initramfs images with `dracut`.

```bash title="Setup Disk Unlock (Smart Script)"
# --- 1. Find Encrypted Partition ---
echo "🔍 Scanning for LUKS partition..."
PART_NAME=$(lsblk -r -o NAME,FSTYPE | grep crypto_LUKS | head -n 1 | cut -d " " -f 1)

if [ -z "$PART_NAME" ]; then
    echo "❌ No LUKS partition found."
else
    PART_DEV="/dev/$PART_NAME"
    PART_UUID=$(sudo blkid -s UUID -o value "$PART_DEV")

    echo "✅ Target: $PART_DEV"
    echo "🔑 UUID:   $PART_UUID"

    # --- 2. Smart Enroll (Skip if exists) ---
    echo "🔍 Checking existing keys..."
    if sudo systemd-cryptenroll "$PART_DEV" | grep -q "fido2"; then
        echo "✅ FIDO2 already enrolled. Skipping enrollment."
    else
        echo "👉 Enroll New Key: You will be asked for DISK PASSWORD, then TOUCH KEY."
        sudo systemd-cryptenroll --fido2-device=auto "$PART_DEV"
        echo "✅ Enrollment complete."
    fi

    # --- 3. Update /etc/crypttab In-Place ---
    echo "📝 Updating /etc/crypttab..."
    MAPPER_NAME=$(lsblk -rn -o NAME,TYPE | grep crypt | awk '{print $1}' | head -n 1)
    [ -z "$MAPPER_NAME" ] && MAPPER_NAME="${PART_NAME}_crypt"

    [ -f /etc/crypttab ] && sudo cp /etc/crypttab "/etc/crypttab.bak.$(date +%s)"

    if [ -f /etc/crypttab ] && grep -Eq "^[[:space:]]*[^#[:space:]]+[[:space:]]+UUID=${PART_UUID}([[:space:]]|$)" /etc/crypttab; then
        sudo awk -v uuid="UUID=${PART_UUID}" '
            $0 !~ /^[[:space:]]*#/ && $2 == uuid {
                if ($3 == "-") $3 = "none"
                if ($4 == "" || $4 == "-") {
                    $4 = "luks,discard,x-initrd.attach,fido2-device=auto"
                } else {
                    if (("," $4 ",") !~ /,luks,/) $4 = $4 ",luks"
                    if (("," $4 ",") !~ /,x-initrd\.attach,/) $4 = $4 ",x-initrd.attach"
                    if (("," $4 ",") !~ /,fido2-device=/) $4 = $4 ",fido2-device=auto"
                }
            }
            { print }
        ' /etc/crypttab | sudo tee /etc/crypttab.new > /dev/null
        sudo mv /etc/crypttab.new /etc/crypttab
    else
        echo "$MAPPER_NAME UUID=$PART_UUID none luks,discard,x-initrd.attach,fido2-device=auto" | sudo tee -a /etc/crypttab > /dev/null
    fi

    # --- 4. Regenerate All Initramfs Images ---
    echo "⚙️  Regenerating boot images (Dracut)..."
    sudo dracut --regenerate-all --force

    # --- 5. Verify ---
    echo "🔍 Verifying initramfs..."
    if sudo lsinitrd | grep -q fido2; then
        echo "---------------------------------------------------"
        echo "🎉 SUCCESS! 'fido2' module found in boot image."
        echo "   You can reboot now. When asked for password, TOUCH YUBIKEY."
        echo "---------------------------------------------------"
    else
        echo "⚠️  WARNING: 'fido2' module missing. Check logs."
    fi
fi
```

To check if your setup was successful, run:

```bash title="Verify Dracut Image for FIDO2"
$ sudo systemd-cryptenroll /dev/nvme0n1p3
SLOT TYPE
   0 password
   1 fido2
$ sudo lsinitrd | grep fido2
$ cat /etc/crypttab
# <mapper_name> UUID=<uuid> none luks,discard,x-initrd.attach,fido2-device=auto
```

To test the configuration, reboot your system. When prompted for the disk password during boot, simply touch your YubiKey to unlock the LUKS-encrypted partition.

!!! warning "Risky Operation"

    This process modifies core boot configuration. If misconfigured, it may render your system unbootable. Always keep backups and a live USB ready for recovery.

## Use YubiKey to Login

To enhance your system's security further, you can also configure your Linux desktop login to use the same YubiKey for authentication. This allows you to log in by simply touching your YubiKey, providing both convenience and strong security.

You can read more about this setup [here](./Use-Yubikey-For-PAM-Auth.md).
