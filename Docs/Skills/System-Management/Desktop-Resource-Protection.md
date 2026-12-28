# Desktop Resource Protection

Desktop resource protection is enabled by default in AnduinOS. It keeps the desktop shell, compositor, audio pipeline, and whichever window you are actively using responsive even when background builds, containers, or memory-heavy workloads saturate CPU, disk I/O, or RAM.

When the system has spare capacity, background jobs use it normally. When resources are contested, AnduinOS prioritizes the active graphical session and foreground application first, absorbs memory bursts with Zram and disk swap, and lets `systemd-oomd` terminate only runaway application cgroups if memory pressure becomes unsustainable.

!!! info "How this fits with Swap and Sysctl"

    This page covers **cgroup v2 resource prioritization, desktop memory-reclamation protection, and OOM boundaries** shipped by `anduinos-uresourced`. For **Zram, Zswap, disk swap, and `vm.swappiness`**, see [Swap Control Strategy](Swap-Control-Strategy.md). For **runtime kernel sysctls**, see [System Tweaks and Sysctl](System-Tweaks-and-Sysctl.md). For the **graphical interface walkthrough**, see [Virtual Memory Control](../../Applications/System/Virtual-Memory-Control/Virtual-Memory-Control.md).

## How it works

AnduinOS packages unmodified upstream **`uresourced` 0.5.5** (built with application management enabled and without custom C patches) as `anduinos-uresourced`, recommended by `anduinos-desktop`. Together with Zram/Swap and scoped `systemd-oomd` drop-ins, it forms a three-layer architecture:

```mermaid
flowchart TD
    Host["AnduinOS Desktop (cgroup v2 + systemd)"] --> UserSlice["user.slice -> user-UID.slice"]
    UserSlice --> Session["session.slice — GNOME Shell, Compositor, Audio"]
    UserSlice --> AppSlice["app.slice — User Applications"]
    UserSlice --> BgSlice["background.slice — Background Services"]

    UresSys["uresourced.service (system)"] -->|"Propagates MemoryMin = 250 MiB"| UserSlice
    UresUsr["uresourced.service (user)"] -->|"Boosts focused window: CPUWeight=300, IOWeight=300"| AppSlice

    AppSlice --> Focused["Focused App (Weight 300)"]
    AppSlice --> Unfocused["Background Apps / Builds (Weight 100)"]

    Swap["Layer 2: LZ4 Zram (prio 100) -> Disk Swap"] -.->|"Absorbs spikes before OOM"| UserSlice
    Oomd["Layer 3: systemd-oomd (PSI >= 80% for 20s)"] -->|"Kills runaway cgroup only"| AppSlice
    Oomd -->|"Kills runaway cgroup only"| BgSlice
```

### 1. Desktop session memory protection (`session.slice`)

When memory gets tight, an unprotected Linux desktop can swap out `gnome-shell` or compositor pages to satisfy an allocation in another app, causing mouse and window-switch freezes.

`uresourced` prevents this by propagating **`MemoryMin=250 MiB`** down the required cgroup v2 hierarchy (`user.slice` → `user-<uid>.slice` → `session.slice`) for the active graphical user, capped by a shared budget of **`MaxMemoryMin=10%`** of physical RAM across active users:

* **`MemoryMin` is reclaim protection, not locked RAM.** Unused memory inside that floor remains available to applications; the kernel simply avoids reclaiming or swapping out active desktop pages below the threshold.
* **Active user boost:** The active graphical user slice also receives `CPUWeight=500` and `IOWeight=500` relative to inactive users or background system load.

### 2. Foreground application priority (`app.slice`)

As you switch focus between windows in GNOME, the per-user `uresourced.service` dynamically raises the currently focused application's cgroup **CPU weight and I/O weight to `300`** (compared to the default background weight of `100`), resetting the previously focused application back to `100`.

* Background compilations, indexing, and updates still use all idle cores and disk bandwidth.
* Under contention, the window you are interacting with gets scheduled ahead of background work.
* I/O weight enforcement depends on the underlying storage scheduler supporting cgroup v2 I/O weights.

### 3. Scoped memory-pressure termination (`systemd-oomd`)

If memory bursts exceed physical RAM, LZ4 Zram, and disk swap and severe thrashing begins, `anduinos-uresourced` configures `systemd-oomd` with fixed cgroup boundaries:

* **Monitored slices:** User `app.slice` and `background.slice` (`ManagedOOMMemoryPressure=kill`, `ManagedOOMMemoryPressureLimit=80%`, `ManagedOOMMemoryPressureDurationSec=20s`).
* **Protected from coarse kills:** Root (`-.slice`) and top-level user managers (`user@.service`) are set to `ManagedOOMMemoryPressure=auto`, keeping `session.slice` outside the monitored target set so a leaking app does not take down your graphical desktop.
* **PSI vs. RAM usage:** PSI (Pressure Stall Information) measures the percentage of time tasks are stalled waiting for memory, not raw RAM percentage. High cache or Zram usage with low stall time will not trigger a kill.
* **User notification:** When `systemd-oomd` terminates a cgroup, GNOME displays a desktop notification explaining what was stopped. An entire application scope or terminal job can be affected. The kernel OOM killer remains the final fallback if `systemd-oomd` cannot recover memory in time.

## Managing settings in the GUI

Open **Virtual Memory Control → Memory Protection** from the application menu, or open **Control Panel → System → Virtual Memory Settings** (searching Control Panel for **Memory Protection** or **Resource Allocation** opens the same app).

Leave **Prioritize resources needed by the desktop (recommended)** enabled for normal use. Select **Apply Settings** and authorize via Polkit whenever you make a change. Saved settings persist across logins, reboots, and package upgrades.

Expand **Advanced settings** to inspect or adjust the two underlying controls:

| Setting | Default / Recommended | Allowed Range / Presets | Purpose |
| --- | --- | --- | --- |
| **Desktop memory protection** | `250 MiB` | `32`–`4096 MiB` (capped by `MaxMemoryMin=10%`) | Reclaim-protection floor (`MemoryMin`) for the active graphical `session.slice`. Does not statically reserve RAM or limit app memory. |
| **Foreground application priority** | **Recommended** (`300`) | **Normal** (`100`), **Recommended** (`300`), **Higher** (`500`) | Sets both `ActiveCPUWeight` and `ActiveIOWeight` for the currently focused application window. |

* **Apply Settings:** Shows live progress while saving `/etc/uresourced.conf` and reloading the system and active user `uresourced` services. If applying to a service fails, the saved file remains in place and **Advanced Output** displays the exact error.
* **Restore Recommended Settings:** Resets the enable switch, `250 MiB` memory protection, and **Recommended** (`300`) foreground priority (followed by **Apply Settings**). It modifies only machine controls and leaves any personal `~/.config/uresourced.conf` untouched.
* **Turning protection off:** Preserves your tuned numeric values in `/etc/uresourced.conf` so re-enabling restores them. Turning off `uresourced` does **not** disable `systemd-oomd` pressure boundaries, GNOME notifications, or Zram/Swap settings.
* **Built-in Stress Test:** Switch to the **Stress Test** tab in [Virtual Memory Control](../../Applications/System/Virtual-Memory-Control/Virtual-Memory-Control.md) to safely push memory above 100% of physical RAM and observe Zram, disk swap, and desktop responsiveness live.

## Files, services, and layering

AnduinOS uses a **single persistent configuration file** (`/etc/uresourced.conf`) with zero hidden generated config layers. Both the GUI helper and direct administrator edits read and write this same dpkg conffile.

| Path | Owner | Role |
| --- | --- | --- |
| `/etc/uresourced.conf` | `anduinos-uresourced` (dpkg conffile) | Single machine configuration for `uresourced` and the `[AnduinOS] Enabled` switch. |
| `~/.config/uresourced.conf` | Local user *(optional)* | Upstream XDG per-user override for application policy. When present, it **replaces** system application policy rather than merging keys; the GUI reports active personal overrides without editing them. |
| `/run/systemd/user/session.slice.d/99-uresourced.conf` | Generated at runtime by `uresourced` | Passes the active graphical user's `MemoryMin`, `CPUWeight`, and `IOWeight` to `session.slice`. |
| `/usr/lib/systemd/system/uresourced.service` | `anduinos-uresourced` | System daemon managing `user.slice`, `user-<uid>.slice`, and generating the `session.slice` drop-in. |
| `/usr/lib/systemd/system/uresourced.service.d/30-anduinos-policy.conf` | `anduinos-uresourced` | Adds `ExecCondition=/usr/lib/anduinos-uresourced/helper check-enabled` and `Restart=on-failure`. |
| `/usr/lib/systemd/user/uresourced.service.d/30-anduinos-policy.conf` | `anduinos-uresourced` | Same `ExecCondition` check for the per-user daemon that tracks foreground window focus. |
| `/usr/lib/systemd/user/app.slice.d/30-anduinos-resource-policy.conf` | `anduinos-uresourced` | Enables `systemd-oomd` (`ManagedOOMMemoryPressure=kill`, `80%`, `20s`) on user apps. |
| `/usr/lib/systemd/user/background.slice.d/30-anduinos-resource-policy.conf` | `anduinos-uresourced` | Same `systemd-oomd` pressure policy on user background services. |
| `/usr/lib/systemd/system/user@.service.d/30-anduinos-resource-policy.conf` | `anduinos-uresourced` | Sets `ManagedOOMMemoryPressure=auto` to avoid coarse whole-user kills. |
| `/usr/lib/systemd/system/-.slice.d/30-anduinos-resource-policy.conf` | `anduinos-uresourced` | Sets `ManagedOOMMemoryPressure=auto` on root slice. |
| `/usr/lib/anduinos-uresourced/helper` | `anduinos-uresourced` | Small Polkit helper (`com.anduinos.ResourcePolicy.configure`) used by the GUI to atomically update `/etc/uresourced.conf` and reload services. |

### Default `/etc/uresourced.conf`

```ini
[Global]
MaxMemoryMin=10%

[ActiveUser]
MemoryMin=250M
IOWeight=500
CPUWeight=500

[SessionSlice]

[AppBoost]
ActiveCPUWeight=300
ActiveIOWeight=300
BoostCPUWeightInc=200
BoostIOWeightInc=200

[AnduinOS]
Enabled=true
```

The `[AnduinOS]` section is ignored by upstream `uresourced` and read by `ExecCondition` via `/usr/lib/anduinos-uresourced/helper check-enabled` so both the system and user daemons honor the same machine switch across reboots and upgrades. If `Enabled` is omitted, protection defaults to enabled.

### Example runtime drop-in (`/run/systemd/user/session.slice.d/99-uresourced.conf`)

When a graphical session is active, upstream `uresourced` writes:

```ini
[Slice]
# Generated by uresourced to pass user memory allocations to the users session.slice
MemoryMin=262144000
MemoryLow=0
CPUWeight=500
IOWeight=500
```

## Inspecting and troubleshooting from the terminal

Check that both the system and per-user daemons are running:

```bash
systemctl status uresourced
systemctl --user status uresourced
```

Verify that `MemoryMin` is propagated across the cgroup v2 hierarchy (returns `MemoryMin=262144000` for the default `250 MiB` on machines with >= 2.5 GiB RAM):

```bash
systemctl show user.slice -p MemoryMin
systemctl --user show session.slice -p MemoryMin
```

Inspect the runtime drop-in generated by `uresourced` for your graphical session:

```bash
cat /run/systemd/user/session.slice.d/99-uresourced.conf
```

Inspect active `systemd-oomd` cgroup boundaries, current memory PSI, and any recent terminations:

```bash
oomctl
journalctl -u systemd-oomd --since today
```

!!! tip "Focused window weight after restarting the user daemon"

    On upstream `uresourced` 0.5.5, restarting the per-user `uresourced.service` (such as immediately after clicking **Apply Settings**) can leave the currently focused window at normal weight (`100`) until focus changes. Switching to another window and back immediately reapplies your foreground weight.

## Manual tuning, disabling, and package lifecycle

### Manual editing

Because `/etc/uresourced.conf` is a standard dpkg conffile, you can edit it directly with your preferred editor. To disable protection manually without removing the package, set `Enabled=false` under `[AnduinOS]`:

```ini
[AnduinOS]
Enabled=false
```

After editing `/etc/uresourced.conf` manually, either click **Apply Settings** on the **Memory Protection** tab or reboot so both the system daemon and active user managers reload the updated `session.slice` drop-in.

Note that saving through the GUI reformats `/etc/uresourced.conf` with Python's standard INI writer (which can normalize or drop inline comments) while preserving unrelated INI keys and custom out-of-range values until you explicitly change them or click **Restore Recommended Settings**.

### Removing or reinstalling packages

* **Removing `anduinos-swapcontrol-gtk` (Virtual Memory Control):** Leaves `anduinos-uresourced`, its services, and `/etc/uresourced.conf` running and intact.
* **Removing `anduinos-uresourced` (`sudo apt remove anduinos-uresourced`):** Stops the service and retains `/etc/uresourced.conf` for future reinstallation. Opening **Virtual Memory Control → Memory Protection** then displays a one-click **Install Memory Protection** recovery button (backed by `/usr/lib/anduinos-swapcontrol/helper install-memory-protection` with a live progress bar and expandable **Advanced Output**).
* **Purging `anduinos-uresourced` (`sudo apt purge anduinos-uresourced`):** Removes `/etc/uresourced.conf` following standard dpkg conffile rules.

*(Minimum package versions: `anduinos-uresourced` >= `0.5.5-2` and `anduinos-swapcontrol-gtk` >= `2.0.5-7`; `2.1.1-7` or later for the always-visible tab and in-app recovery installer.)*

## Why MGLRU `min_ttl_ms` stays at `0`

Ubuntu 26.04 and 26.10 kernels enable Multi-Gen LRU (`/sys/kernel/mm/lru_gen/enabled = 0x0007`) while keeping `/sys/kernel/mm/lru_gen/min_ttl_ms` at `0` (disabled). AnduinOS intentionally keeps `min_ttl_ms = 0`—matching Ubuntu and Fedora Workstation—rather than setting `500` or `1000`.

In mainline `mm/vmscan.c`, when `min_ttl_ms > 0` triggers, `kswapd0` invokes the **global single-PID kernel OOM killer** (`out_of_memory()`), bypassing `systemd-oomd` and ignoring available disk swap. In controlled 4 vCPU / 4 GiB RAM KVM benchmarks on AnduinOS (`1.9 GiB` LZ4 Zram + `5 GiB` disk swap + `250 MiB` `session.slice` protection):

* **Multi-process browser leak vs. innocent IDE (`1 × 1.4 GiB` IDE vs. `10 × 460 MiB` browser):** Under `min_ttl_ms = 0`, Zram and disk swap absorbed the burst with zero OOM kills and GNOME Shell P95 latency stayed at `2.67 ms`. Under `min_ttl_ms = 1000`, `kswapd0` killed the innocent `1.4 GiB` IDE in `1.60 s` while all 10 leaking browser workers survived.
* **Fast legitimate allocation (`5.8 GiB` Stress Test at `150%` RAM):** Under `min_ttl_ms = 0`, the burst completed smoothly in `11.0 s` (GNOME max latency `9.38 ms`). Under `min_ttl_ms = 500` and `1000`, the kernel OOM killer aborted it in `< 3 s` while `~4 GiB` of disk swap was still unused.

If you run a swapless, very low-RAM system dedicated primarily to web browsing and explicitly want MGLRU thrash-kill enabled, you can opt in locally with a single `tmpfiles.d` drop-in:

```bash
printf 'w- /sys/kernel/mm/lru_gen/min_ttl_ms - - - - 1000\n' | sudo tee /etc/tmpfiles.d/90-custom-mglru.conf >/dev/null
sudo systemd-tmpfiles --create /etc/tmpfiles.d/90-custom-mglru.conf
```

For full kernel tuning details, see [System Tweaks and Sysctl](System-Tweaks-and-Sysctl.md#why-mglru-min_ttl_ms-stays-at-0-kernel-default).

## Related documentation

* [Virtual Memory Control](../../Applications/System/Virtual-Memory-Control/Virtual-Memory-Control.md) — Graphical overview of Memory Usage, Memory Compression, Disk Swap, Memory Protection, and Stress Test.
* [Swap Control Strategy](Swap-Control-Strategy.md) — Zram, Zswap, disk swap, and `vm.swappiness` layering.
* [System Tweaks and Sysctl](System-Tweaks-and-Sysctl.md) — Desktop and server kernel sysctl policy and MGLRU notes.
* [Differences From Ubuntu](../../Differences-From-Ubuntu.md) — Complete summary of how AnduinOS layers on top of Ubuntu.
