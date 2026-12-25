# System Tweaks and Sysctl

AnduinOS applies runtime kernel tuning through `sysctl.d` drop-in files shipped by `anduinos-system-tweaks` (desktop) or `anduinos-system-tweaks-server` (server). These settings take effect via `systemd-sysctl.service` at boot and can be inspected or overridden at runtime without rebuilding GRUB or rebooting.

!!! info "Runtime `sysctl` vs. boot-time kernel parameters"

    This page covers **runtime kernel variables** under `/proc/sys` (`/etc/sysctl.d/*.conf`), such as `fs.inotify.*`, TCP BBR, and `vm.dirty_*`. For **boot-time GRUB command-line parameters** (`/proc/cmdline`, `/etc/default/grub`), see [Update Kernel Parameters](Update-Kernel-Parameters.md). For **Zram, Zswap, and `vm.swappiness` management**, see [Swap Control Strategy](Swap-Control-Strategy.md).

## How `sysctl.d` layering works

At boot (and whenever `sudo sysctl --system` runs), `systemd-sysctl` collects `.conf` files from `/usr/lib/sysctl.d/`, `/run/sysctl.d/`, and `/etc/sysctl.d/`, then applies them in **lexicographic order by filename** across all directories. Later filenames override earlier ones; a file in `/etc/sysctl.d/` only shadows a file in `/usr/lib/sysctl.d/` when both share the exact same filename.

Upstream Ubuntu and GNOME packages ship rules in `/usr/lib/sysctl.d/` up through `55-*` (for example, `30-localsearch.conf` sets `fs.inotify.max_user_watches = 65536`, and `50-default.conf` / `55-bufferbloat.conf` set `net.core.default_qdisc = fq_codel`). AnduinOS therefore places its drop-ins starting at `60-` so they take precedence over upstream defaults while staying below user overrides:

| Priority | File | Owner | Role |
|---|---|---|---|
| Highest | `/etc/sysctl.d/95-*.conf` or `99-*.conf` | Local administrator | Your custom permanent overrides (preserved across upgrades) |
| GUI override | `/etc/sysctl.d/90-anduinos-swapcontrol.conf` | `anduinos-swapcontrol-gtk` | Swappiness chosen in Virtual Memory Control |
| Zram swap layer | `/etc/sysctl.d/70-anduinos-swap.conf` | `anduinos-swap-config` | `vm.swappiness = 100`, `vm.page-cluster = 0` |
| AnduinOS baseline | `/etc/sysctl.d/60-anduinos-tweaks.conf` *(or `60-anduinos-tweaks-server.conf`)* | `anduinos-system-tweaks` *(or `-server`)* | Desktop or server kernel tuning baseline |
| Upstream defaults | `/usr/lib/sysctl.d/10-*.conf` … `55-*.conf` | Ubuntu / systemd / procps / GNOME | Stock distribution defaults |

```
95-*.conf / 99-*.conf            ← your custom overrides (highest priority)
    ↑
90-anduinos-swapcontrol.conf     ← Virtual Memory Control GUI choice
    ↑
70-anduinos-swap.conf            ← Zram swap defaults (swappiness=100, page-cluster=0)
    ↑
60-anduinos-tweaks*.conf         ← AnduinOS desktop/server baseline (inotify, BBR+fq, dirty ratios, AppArmor)
    ↑
10-* .. 55-*.conf                ← upstream /usr/lib/sysctl.d/ defaults (localsearch, bufferbloat, etc.)
```

!!! warning "Do not edit `60-anduinos-tweaks.conf` or `70-anduinos-swap.conf` directly"

    Those files are owned by APT packages and are overwritten during package upgrades. Always put personal overrides in a separate `95-` or `99-` file under `/etc/sysctl.d/`.

## Desktop defaults (`anduinos-system-tweaks`)

Desktop installations ship `/etc/sysctl.d/60-anduinos-tweaks.conf` with the following settings:

| Parameter | Desktop value | Purpose |
|---|---|---|
| `fs.inotify.max_user_instances` | `524288` | Raises per-user inotify instance quota for IDEs, desktop services, and containers. |
| `fs.inotify.max_user_watches` | `524288` | Prevents `ENOSPC` file-watcher exhaustion in VS Code, JetBrains IDEs, build tools, and sync clients. |
| `fs.inotify.max_queued_events` | `524288` | Raises per-instance queued event limit during bursts of file changes. |
| `net.core.default_qdisc` | `fq` | Uses Fair Queueing pacing required by TCP BBR (overrides upstream `fq_codel`). |
| `net.ipv4.tcp_congestion_control` | `bbr` | Enables BBR congestion control for better throughput and lower latency under packet loss. |
| `net.ipv4.tcp_fastopen` | `3` | Enables TCP Fast Open for both client and server sockets. |
| `net.core.rmem_max` / `net.core.wmem_max` | `2500000` | Raises maximum socket receive and send buffer sizes to ~2.5 MB (useful for QUIC/HTTP3 and high-BDP links). |
| `vm.dirty_background_bytes` / `vm.dirty_bytes` | `67108864` (64 MiB) / `268435456` (256 MiB) | Replaces percentage-based dirty ratios (`vm.dirty_*_ratio = 0`) with fixed byte ceilings so large-RAM machines flush writes steadily instead of stalling desktop UI responsiveness. |
| `vm.watermark_boost_factor` / `vm.watermark_scale_factor` | `0` / `125` | Disables bursty watermark boosting and keeps slightly more proactive memory reclaim headroom to reduce interactive desktop stutters. |
| `vm.max_map_count` | `2147483642` | Raises virtual memory mapping limit for modern Steam/Proton games, databases, and large development workloads. |
| `vm.vfs_cache_pressure` | `50` | Keeps directory and inode caches in memory longer for snappier file browsing and builds. |
| `vm.swappiness` | `10` | Disk-swap fallback; overridden to `100` by `70-anduinos-swap.conf` when `anduinos-swap-config` (Zram) is installed. |
| `kernel.apparmor_restrict_unprivileged_userns` | `0` | Allows Electron apps and AppImages to create unprivileged user namespaces without per-app AppArmor profiles. |

### Why `fs.inotify.max_user_watches` defaults to `524288`

`fs.inotify.max_user_watches` is a **per-user quota, not pre-allocated RAM**—raising the limit uses zero extra memory while idle. However, each **active** watch pins an `inode` and watch structure in **unswappable kernel Slab memory** (~1–1.5 KB per active watch, slightly more on Btrfs than ext4). Because kernel Slab memory cannot be compressed into Zram or moved to disk swap, the limit also serves as a safety boundary against runaway scripts or misconfigured watchers exhausting memory on 4 GB–16 GB machines.

* For most users (4 GB–16 GB RAM, general desktop and full-stack development), **`524288` requires no changes**.
* On **32 GB+ RAM workstations** running multiple IDEs, large monorepos, parallel worktrees, or heavy sync clients simultaneously, you can safely raise `max_user_watches` to `1048576` using a `95-` override below. Before raising the limit, make sure your IDE and build tools exclude generated directories such as `node_modules`, `target`, `dist`, and `.venv`.

### Why MGLRU `min_ttl_ms` stays at `0` (kernel default)

Ubuntu 26.04/26.10 kernels ship with Multi-Gen LRU enabled (`/sys/kernel/mm/lru_gen/enabled` = `0x0007`) and `/sys/kernel/mm/lru_gen/min_ttl_ms` set to `0`. While some browser-centric systems (such as ChromeOS) set `min_ttl_ms = 1000` to trigger immediate kernel OOM kills under thrashing, AnduinOS intentionally keeps the upstream default `0` (matching Ubuntu and Fedora Workstation) because desktop responsiveness is already protected by [Desktop Resource Protection](Desktop-Resource-Protection.md) (`uresourced` reserving `session.slice` `MemoryMin` + cgroup-scoped `systemd-oomd`) together with Zram and disk swap:

* **Avoids killing the wrong application:** `min_ttl_ms` invokes the global single-PID kernel OOM killer (`out_of_memory()`), which scores individual processes rather than application cgroups. In testing, a single innocent IDE or VM can be killed ahead of a multi-process browser leaking far more total RAM across many smaller renderer processes, and GNOME desktop apps (`oom_score_adj=200`) are preferentially sacrificed ahead of background terminal jobs (`oom_score_adj=0`).
* **Preserves bursty workloads and swap headroom:** Fast legitimate allocations (parallel builds, large datasets, local models, or Virtual Memory Control's stress test above 100% RAM) can fill physical RAM faster than `min_ttl_ms` allows pages to age, triggering premature kernel OOM kills even while gigabytes of disk swap remain free and memory PSI is still low.
* **Optional for power users:** If you run a very low-RAM, browser-only machine without disk swap and specifically want immediate kernel OOM relief over swap tolerance, you can opt in locally without modifying packaged files:

```bash
printf 'w- /sys/kernel/mm/lru_gen/min_ttl_ms - - - - 1000\n' | sudo tee /etc/tmpfiles.d/90-custom-mglru.conf >/dev/null
sudo systemd-tmpfiles --create /etc/tmpfiles.d/90-custom-mglru.conf
```

### Other desktop policies in `anduinos-system-tweaks`

In addition to `60-anduinos-tweaks.conf`, the desktop `anduinos-system-tweaks` package also ships:

* **Faster user-session logout/shutdown:** `/usr/lib/systemd/user.conf.d/20-anduinos-shutdown-timeout.conf` sets `DefaultTimeoutStopSec=10s` for desktop user sessions (and a matching drop-in for `spice-vdagentd`) so unresponsive desktop apps do not stall logout or shutdown for 90 seconds. System-level services (`PID 1`) keep the upstream 90-second default.
* **Btrfs NoCOW for high-write storage:** `/usr/lib/tmpfiles.d/20-anduinos-btrfs-nocow.conf` applies `chattr +C` (without creating missing directories) to `/var/lib/libvirt/images`, `/var/tmp`, `/var/lib/postgresql`, `/var/lib/mariadb`, and `/var/lib/mysql` on Btrfs filesystems, while leaving container image stores and user home directories on standard copy-on-write.
* **Per-device I/O schedulers:** `/usr/lib/udev/rules.d/60-anduinos-io-scheduler.rules` selects `none` for NVMe drives, `mq-deadline` for non-rotational SATA/SCSI/MMC flash drives, and `bfq` for rotational HDDs to preserve desktop responsiveness under heavy disk I/O.
* **Background maintenance throttling:** systemd drop-ins lower `CPUWeight=20` and `IOWeight=20` (with `Nice=10` for `apt-daily`, `apt-daily-upgrade`, and `dpkg-db-backup`, and preserving `Nice=19` / idle I/O class for `man-db`) so unattended maintenance stays out of the way of foreground apps.
* **Persistent `journald` disk cap:** `/usr/lib/systemd/journald.conf.d/20-anduinos.conf` sets `SystemMaxUse=1000M` so system logs do not grow unbounded on small disks.
* **Wine/Proton `ntsync` autoload (AnduinOS 2.0.8+ / 2.1.2+):** `/usr/lib/modules-load.d/anduinos-ntsync.conf` loads the kernel `ntsync` module at boot on Resolute/Stonking kernels so `/dev/ntsync` is immediately available to unprivileged Wine/Proton games.
* **Wi-Fi regulatory domain (separate package):** automatic timezone-based Wi-Fi regulatory domain configuration is shipped in its own removable package, `anduinos-network-tweaks`, managed in [Control Panel → Wireless Region](../../Applications/System/Control-Panel/Control-Panel.md#wireless-region) and documented in full in [Wi-Fi Regulatory Domain](Wi-Fi-Regulatory-Domain.md).

## Server profile (`anduinos-system-tweaks-server`)

For headless or server workloads, `anduinos-system-tweaks-server` replaces `anduinos-system-tweaks` (`Conflicts`/`Replaces`) and installs `/etc/sysctl.d/60-anduinos-tweaks-server.conf`. It keeps the `524288` inotify limits and BBR + `fq` networking while tuning memory, concurrency, and AppArmor for server workloads:

| Parameter | Desktop (`anduinos-system-tweaks`) | Server (`anduinos-system-tweaks-server`) |
|---|---|---|
| `vm.swappiness` *(fallback)* | `10` | `60` |
| `vm.vfs_cache_pressure` | `50` | `100` |
| `vm.dirty_background_bytes` / `vm.dirty_bytes` | `64 MiB` / `256 MiB` (`ratio = 0`) | *(uses ratio `10` / `20`)* |
| `vm.watermark_boost_factor` / `vm.watermark_scale_factor` | `0` / `125` | *(kernel default)* |
| `vm.max_map_count` | `2147483642` | *(kernel default)* |
| `vm.dirty_background_ratio` / `vm.dirty_ratio` | `0` / `0` *(byte ceilings active)* | `10` / `20` |
| `net.core.somaxconn` | *(kernel default)* | `4096` |
| `fs.file-max` / `fs.aio-max-nr` | *(kernel default)* | `2097152` / `2097152` |
| `kernel.apparmor_restrict_unprivileged_userns` | `0` *(Electron/AppImage compatible)* | `1` *(strict AppArmor restriction)* |
| 10s user shutdown timeout & Btrfs NoCOW tmpfiles | Included | Not included |

To switch profiles:

```bash title="Switch to server tweaks"
sudo apt install anduinos-system-tweaks-server
```

```bash title="Switch back to desktop tweaks"
sudo apt install anduinos-system-tweaks
```

## Inspecting active values and override order

Check the live kernel values currently in effect:

```bash
sysctl fs.inotify.max_user_instances \
       fs.inotify.max_user_watches \
       fs.inotify.max_queued_events \
       net.core.default_qdisc \
       net.ipv4.tcp_congestion_control \
       vm.swappiness
```

View the exact file load order `systemd-sysctl` uses (later entries win):

```bash
systemd-analyze cat-config sysctl.d
```

Or search for a specific parameter across both system and administrator directories:

```bash
grep -rn "fs.inotify\|default_qdisc\|swappiness" /usr/lib/sysctl.d/ /etc/sysctl.d/ 2>/dev/null
```

## Adding custom overrides safely

Create a `95-` (or `99-`) file under `/etc/sysctl.d/` so it sorts after AnduinOS's `60-`, `70-`, and `90-` files and is never touched by package updates. For example, to raise `max_user_watches` on a 32 GB+ development workstation:

```bash
sudo tee /etc/sysctl.d/95-custom-inotify.conf >/dev/null <<'EOF'
fs.inotify.max_user_watches = 1048576
EOF

sudo sysctl --system
```

!!! note "Use `sysctl --system`, not `sysctl -p`"

    Running `sudo sysctl -p` without arguments only reads `/etc/sysctl.conf` and ignores `/etc/sysctl.d/*.conf`. Always use `sudo sysctl --system` so the full priority chain is reloaded consistently with boot.

### Reverting custom changes or restoring Ubuntu defaults

To remove your custom override and fall back to AnduinOS defaults:

```bash
sudo rm /etc/sysctl.d/95-custom-inotify.conf
sudo sysctl --system
```

If you want to revert to stock Ubuntu/kernel `sysctl` defaults entirely, uninstall `anduinos-system-tweaks` (and optionally `anduinos-swap-config`, see [Swap Control Strategy](Swap-Control-Strategy.md#uninstalling-anduinos-swap-config)) and run `sudo sysctl --system`.

For encrypted SSD/NVMe `dm-crypt` workqueue tuning (`/etc/crypttab`), see [LUKS2 Disk Encryption Performance](LUKS2-Disk-Encryption-Performance.md).
