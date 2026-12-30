# Enable or disable the firewall on AnduinOS

!!! note "Check the current firewall state"

    Run `sudo ufw status verbose` before changing settings. The firewall can be disabled on a fresh installation; previous configuration or setup choices may change its state. The screenshots below show an enabled firewall.

!!! danger "Do Not Lock Out Your SSH Session"

    Before enabling UFW remotely, allow the port actually used by your SSH server. For the standard OpenSSH profile, inspect and allow it with:

    ```bash
    sudo ufw app info OpenSSH
    sudo ufw allow OpenSSH
    ```

    If SSH uses a different port, allow that TCP port instead. For example, `sudo ufw allow 2222/tcp` applies only to a server listening on port 2222. Keep console or other recovery access available: enabling UFW can interrupt existing connections. After enabling it, test a new SSH connection before closing your current session.

## What does the firewall protect?

UFW filters network traffic according to its rules and default policies. A disabled firewall does not establish that the computer has no listening services or is inherently secure. Installed applications, remote-access settings and local-network services affect what is reachable.

Allow only the services you intend other devices to reach. Router rules and cloud security groups control traffic at other points in the network; they do not make the computer's own firewall irrelevant. See the [Ubuntu firewall guide](https://documentation.ubuntu.com/server/how-to/security/firewalls/index.html) for UFW configuration basics.

## (Recommended) Enable Firewall via Welcome Center

For most users, the easiest way to manage your firewall without touching the command line is through the **AnduinOS Welcome Center**:

1. Open **Welcome Center** (AnduinOS OOBE) from your application menu.
2. Navigate to the **Digital Sovereignty, Under Your Control** page.
3. Locate the **Network Firewall (UFW)** card and toggle it **On**.

The Welcome Center will securely enable the firewall in the background.

To configure local discovery, open **Control Panel → Network and Internet → Firewall** and use **Local Network Discovery (mDNS)** on the **Overview** page.

## (Recommended) Advanced Configuration via Firewall App

While the Welcome Center provides a convenient on/off switch, you will often need to create specific rules (such as allowing SSH, or opening a port for a web server), inspect live connections, or review listening ports and blocked events. For this, AnduinOS includes a dedicated graphical application called **Firewall** (`anduinos-ufwall-gtk`), organized into two sidebar groups:

- **Protection:** **Overview**, **Rules**, and **Profiles**
- **Monitoring:** **Live Traffic** and **Ports & Logs**

1. Open your application menu and search for **Firewall** (or launch it from **Control Panel → Network and Internet → Firewall**).
   *(If it is not installed, install it from **Software** (GNOME Software) or terminal: `sudo apt install anduinos-ufwall-gtk`.)*
2. Enter your password when prompted to authorize read-only firewall inspection.
3. On **Overview**, turn the top **Protection Spotlight** switch on. If you are working remotely, allow your actual SSH port as described above first.

![AnduinOS Firewall Overview page showing Protected status, summary KPI cards, Default Policies, mDNS, and Log Level](images/firewall-active-status.png){ width=840 }

- **Protection Spotlight:** Shows **Protected** (emerald green) when UFW is active and default incoming traffic is denied or rejected. If UFW is active while **Incoming** is set to **Allow**, the spotlight and sidebar status pill downgrade to an amber **Permissive Incoming** warning so you can spot an overly open policy immediately.
- **Summary cards:** Click **Active Rules**, **Listening Ports**, or **Blocked Events** to jump directly to the corresponding section. When UFW is off, **Active Rules** and **Blocked Events** display **Inactive** instead of stale counts.
- **Default Policies:** Sets how traffic is handled when no custom rule matches (typically **Incoming: Deny** and **Outgoing: Allow**). Switching **Outgoing** to **Deny** or **Reject** asks for confirmation first to prevent accidental loss of network connectivity.
- **Local Network Discovery (mDNS):** Managed independently of UFW filtering via Avahi.
- **Logging:** Controls UFW kernel log verbosity (`Off`, `Low`, `Medium`, `High`, `Full`) without changing whether the firewall itself is active.

### Allow a service or manage rules

- Open **Profiles** to toggle predefined application profiles (such as **OpenSSH**, **Samba**, or **Warpinator**). Use the search bar to filter by application name, port number (for example `22` or `445`), or description, or use **Quick Allow Port** at the top to open custom ports or port ranges directly.
- Open **Rules** to search, add, edit, or remove individual UFW rules. The sidebar rule and enabled-profile counts stay synchronized whenever rules change.

![AnduinOS Firewall Rules page showing searchable UFW rules with edit and delete actions](images/ufwall-gtk-add-rule.png){ width=840 }

### Inspect live traffic, listening ports, and blocked logs

- Open **Live Traffic** to watch real-time per-process network activity with a unified color scheme (emerald green for **Upload**, blue for **Download**), a responsive search and direction/protocol filter bar, domain resolution toggle, pause control, and one-click IP blocking (with confirmation and an **Undo** toast).
- Open **Ports & Logs** to review active local **Listening Ports** (port, protocol, bind address, and process), **Top Blocked Connections**, **Top Blocked Ports**, and **Recent Blocked Events** (newest first).

![AnduinOS Firewall Live Traffic page with real-time upload/download graph and per-process connections](images/ufwall-gtk-main.png){ width=840 }

See [Enable SSH](./Enable-SSH.md) for instructions on controlling the SSH listener through GNOME Settings. A firewall rule permits traffic but does not start SSH by itself.

## (Alternative) Enable from the command line

Review existing rules and default policies first with `sudo ufw status verbose`. If connected remotely, allow your actual SSH port as described above, then enable filtering and inspect the result:

```bash title="Enable Firewall"
sudo ufw enable
sudo ufw status verbose
```

Which connections are allowed depends on the configured rules and policies. Enabling UFW can interrupt existing SSH sessions; see the [UFW manual](https://manpages.ubuntu.com/manpages/resolute/man8/ufw.8.html) (or run `man ufw`). Test a new connection after enabling it.

## Turn off the firewall and confirm its status

To disable filtering, open **Firewall → Overview** and turn off the top **Protection Spotlight** switch. Authenticate if requested. Use this main switch rather than the separate mDNS switch. In a terminal, the equivalent is:

```bash
sudo ufw disable
sudo ufw status verbose
```

The status should report `inactive`. Disabling UFW keeps its configured rules for later use, but stops enforcing its policy; network services may become reachable. Prefer allowing a specific service when that is the actual goal. Other firewalls on the router or network remain independent.

To enable UFW again, first allow your actual SSH port if you are connected remotely, then run `sudo ufw enable` and inspect `sudo ufw status verbose`. Turning off UFW does not stop an SSH, Samba or other listening service.
