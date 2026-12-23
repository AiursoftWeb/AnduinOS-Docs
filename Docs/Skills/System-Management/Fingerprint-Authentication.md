# Fingerprint Authentication

AnduinOS ships with `fprintd`, `libpam-fprintd`, `libfprint-2-tod1`, and the independent policy package `anduinos-fingerprint-policy` (recommended by `anduinos-desktop`). Once you enroll a fingerprint in **Settings → System → Users → Fingerprint Login**, local fingerprint authentication works automatically across three surfaces:

- **Screen lock:** handled natively by GNOME Display Manager (`/etc/pam.d/gdm-fingerprint`).
- **Administrator dialogs (Polkit):** Software updates, Control Panel privileged actions, Driver Center, Firewall Configuration, and other `pkexec` / PolicyKit prompts (`/etc/pam.d/polkit-1`).
- **Local terminal `sudo` and `sudo -i`:** (`/etc/pam.d/sudo`, `/etc/pam.d/sudo-i`).

On systems without a fingerprint reader—or before any fingerprint is enrolled—`pam_fprintd.so` returns immediately (under 10 ms) and falls straight through to your password with no delay.

## Why `/etc/pam.d/common-auth` is intentionally untouched

Enabling `fprintd` globally through `pam-auth-update --enable fprintd` modifies `/etc/pam.d/common-auth`, which is included by almost every PAM service on Ubuntu—including `/etc/pam.d/gdm-password` and `/etc/pam.d/sshd`. That causes two well-known problems:

1. **GDM lock-screen contention and keyring unlock issues:** GDM already runs `gdm-fingerprint` and `gdm-password` in parallel. Adding `pam_fprintd.so` to `common-auth` puts a second `pam_fprintd` instance inside `gdm-password`, breaking GNOME's Fingerprint Login toggle and GNOME Keyring password unlock behavior on initial sign-in.
2. **Unwanted exposure on remote/auxiliary PAM stacks:** Keeping `pam_fprintd.so` scoped strictly to `polkit-1`, `sudo`, and `sudo-i` avoids altering `sshd`, `login`, or custom PAM services. In addition, `pam_fprintd` natively inspects `PAM_RHOST` and `sd_session_is_remote()` so `sudo` over an SSH session skips fingerprint prompts automatically and goes straight to your password.

## How `anduinos-fingerprint-policy` works

During package configuration—and whenever `dpkg` triggers fire after updates to `/usr/lib/pam.d/polkit-1`, `/etc/pam.d/sudo`, or `/etc/pam.d/sudo-i`—`/usr/libexec/anduinos-fingerprint-policy/pam-sync apply` inserts a bounded managed block directly ahead of `@include common-auth`:

```text
# Managed by anduinos-fingerprint-policy
auth [success=done new_authtok_reqd=done module_unknown=ignore default=ignore] pam_fprintd.so max-tries=2 timeout=10
# End managed by anduinos-fingerprint-policy
```

Key safety guarantees:

- **Two tries, 10-second timeout:** `max-tries=2 timeout=10` allows one accidental misread before falling back cleanly to your password.
- **Zero-lockout guard (`module_unknown=ignore`):** Even if `libpam-fprintd` is removed manually later, PAM ignores the missing module and falls through to password authentication instead of blocking `sudo` or Polkit.
- **No static `/etc/pam.d/polkit-1` conffile conflict:** Ubuntu's `polkitd` ships `/usr/lib/pam.d/polkit-1`. `pam-sync` derives `/etc/pam.d/polkit-1` from `/usr/lib/pam.d/polkit-1` if none exists (or merges the managed block into an existing custom `/etc/pam.d/polkit-1`). Removing the package deletes `/etc/pam.d/polkit-1` cleanly if it has no local customizations, or strips only the managed block if you customized it.
- **Respects existing administrator choices:** If `/etc/pam.d/common-auth` already contains an active `pam_fprintd.so` entry (for example, if you previously ran `pam-auth-update --enable fprintd`) or a target file already has a manual `pam_fprintd.so` rule outside the managed markers, `pam-sync` defers automatically without duplicating prompts.
- **Coexists with YubiKey Security Center:** `anduinos-yubikey-manager` uses separate `# Managed by anduinos-yubikey-manager (sudo)` markers. Installing, toggling, or removing either package leaves the other's PAM block intact.

## Installed and managed files

| Path | Owner | Role |
| --- | --- | --- |
| `/usr/libexec/anduinos-fingerprint-policy/pam-sync` | `anduinos-fingerprint-policy` | Idempotent Python helper managing bounded `pam_fprintd.so` blocks (`apply` / `remove`). |
| `/etc/pam.d/polkit-1` | Managed override (derived from `/usr/lib/pam.d/polkit-1`) | Enables fingerprint authentication for PolicyKit dialogs; removed on uninstall if unmodified. |
| `/etc/pam.d/sudo` | `sudo-common` (managed block by `anduinos-fingerprint-policy`) | Enables local fingerprint authentication for `sudo`. |
| `/etc/pam.d/sudo-i` | `sudo-common` (managed block by `anduinos-fingerprint-policy`) | Enables local fingerprint authentication for `sudo -i`. |
| `/etc/pam.d/common-auth`, `/etc/pam.d/gdm-password`, `/etc/pam.d/sshd` | Untouched | Never modified by `anduinos-fingerprint-policy`. |

## Inspecting status from the command line

Check enrolled fingerprints for your account:

```bash
fprintd-list "$USER"
```

Verify which PAM files reference `pam_fprintd.so` (expect `polkit-1`, `sudo`, `sudo-i`, and `gdm-fingerprint`—not `common-auth` or `gdm-password`):

```bash
grep -rn 'pam_fprintd.so' /etc/pam.d/
```

Re-apply managed blocks manually after a custom PAM edit:

```bash
sudo /usr/libexec/anduinos-fingerprint-policy/pam-sync apply
```

## Uninstalling or opting in on upgraded systems

`anduinos-fingerprint-policy` is recommended (`Recommends`), not required (`Depends`), by `anduinos-desktop`. Removing it disables fingerprint prompts for Polkit and `sudo` immediately—even without `--purge`—while keeping GNOME lock-screen fingerprint unlock intact:

```bash
sudo apt remove anduinos-fingerprint-policy
```

On existing installations upgraded from AnduinOS 2.0.7 or 2.1.1 via `apt upgrade` (which does not pull newly added `Recommends` automatically), opt in anytime with:

```bash
sudo apt install anduinos-fingerprint-policy
```
