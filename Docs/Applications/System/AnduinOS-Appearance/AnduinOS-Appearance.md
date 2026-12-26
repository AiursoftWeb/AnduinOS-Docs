# AnduinOS Appearance

AnduinOS Appearance configures the desktop theme, accent color, wallpaper, taskbar layout, panel widgets, desktop icons, login-screen wallpaper, and settings backup without requiring users to edit GNOME Shell extension preferences individually.

Open **Control Panel → Appearance → AnduinOS Appearance Settings**, or open the application menu and search for **AnduinOS Appearance**. The split-view sidebar organizes controls into five sections: **Theme & Wallpaper**, **Desktop Layout**, **Taskbar**, **Desktop & Windows**, and **Backup & Advanced**.

![AnduinOS Appearance Theme & Wallpaper home page with Light/Dark cards, accent colors, icon pack, and login screen wallpaper](images/theme-and-wallpaper.png)

## Choose a desktop layout

The **Desktop Layout** page shows a live miniature preview of the selected layout before applying it.

![Desktop Layout page with live taskbar preview, 2x2 layout cards, and position bar](images/taskbar-style.png)

Four layouts are available in a 2×2 preview grid:

- **Classic** places the start button and applications in a traditional left-aligned taskbar arrangement.
- **Separated** keeps the start button on the corner while centering application icons.
- **Centered** centers both the start button and application area for a Windows 11-like arrangement.
- **GNOME** restores the standard GNOME top bar layout.

You can place the taskbar at the **Bottom**, **Top**, **Left**, or **Right** of the display using the position bar beneath the layout cards.

Changing the layout also adjusts the start-menu height to fit the smallest connected display. The calculation uses the display's logical height, so it accounts for Wayland scaling and helps keep the menu usable on smaller or scaled screens.

## Configure the taskbar and panel widgets

Open **Taskbar** to tune taskbar sizing, monitor behavior, auto-hide, window grouping, and optional panel widgets.

![Taskbar settings showing Size & Monitors, Behavior, and Panel Elements & Widgets](images/panel-widgets.png)

The **Taskbar** page controls:

- **Size & Monitors:** choose **Compact**, **Standard**, or **Spacious** taskbar size and toggle **Show Taskbar on All Monitors**.
- **Behavior:** toggle **Automatically hide the taskbar**, **Show taskbar when pointer reaches screen edge**, and **Group apps** (combine multiple windows of one app into a single icon).
- **Panel Elements & Widgets:** toggle **Show Activities Button**, **Show Weather** (with inline location settings), and **Show Network** (live upload/download speeds).

Turning off a widget disables its GNOME Shell extension for the current user; it does not uninstall the extension. Turning it on makes the extension available again.

Open **Desktop & Windows** to configure desktop icons (**Show Desktop Icons**, **Show Home Folder**, **Show Trash**, **Show External Drives**, and **Icon Size**), **Window Buttons** (**Right Side** or **Left Side**), **Center New Windows**, and window tiling (**Show Top Window Layout Menu** and **Prompt for Second Window When Snapping**).

## Theme, accent color, and wallpapers

Open **Theme & Wallpaper** to switch between **Light** and **Dark** appearance cards (synchronized with the Fluent shell theme), pick one of the nine GNOME accent colors, select an application icon pack, or change the **Desktop Wallpaper** and **Login Screen Wallpaper** (GDM).

Applying a login-screen wallpaper requires administrator authentication because the GDM theme is shared by all users. Use an image that remains readable behind the login controls. The desktop wallpaper and the login-screen wallpaper are separate settings; changing one does not automatically replace the other.

## Automatic accent synchronization and Flatpak GTK3 themes

The native `anduinos-theme-sync` user service (`theme-sync.service`, `/usr/bin/anduinos-theme-sync`) runs outside GNOME Shell and handles two related tasks:

1. **Fluent accent & color-scheme synchronization:** Watches `org.gnome.desktop.interface` (`color-scheme` and `accent-color`) and keeps Fluent GTK3 (`gtk-theme`), Fluent icons (`icon-theme`), and the GNOME Shell theme (`org.gnome.shell.extensions.user-theme::name`) synchronized across all nine GNOME accent colors and Light/Dark modes—whether changed from AnduinOS Appearance, GNOME Settings, or the Quick Settings Dark Style toggle. Because it runs as a systemd user service rather than a GNOME Shell extension, lock/unlock transitions never tear down or reset themes. Custom non-Fluent themes (such as `Adwaita`, `Papirus`, or third-party GTK/shell themes) are left untouched.
2. **Flatpak GTK3 theme bridge:** Automatically exposes the selected host GTK3 theme as a user-local Flatpak extension under `~/.local/share/flatpak/extension/org.gtk.Gtk3theme.<theme>/<arch>/3.22/` without forcing a global `GTK_THEME` environment variable, leaving unrelated user-defined Flatpak overrides unchanged.

GTK4 and libadwaita applications follow the standard desktop appearance portal instead. Qt applications, websites, and applications with their own theme selector may use separate settings and are not controlled by the GTK3 bridge.

If a compatible Flatpak application keeps the old theme, close every window belonging to that application and open it again. You can inspect the service or run a one-shot sync check with:

```bash title="Inspect or test theme synchronization"
systemctl --user status theme-sync.service
anduinos-theme-sync --once
```

## Backup and advanced settings

The **Backup & Advanced** page lets you **Export GNOME settings** to an `.ini` file, **Import GNOME settings** on another session or installation, reset desktop appearance defaults, or jump directly to **GNOME Tweaks** and **Extension Manager** when you need fine-grained control beyond the built-in switches.

If the panel disappears or an extension behaves unexpectedly, reopen AnduinOS Appearance, restore the intended layout under **Desktop Layout**, and verify that the required extension is enabled. Signing out and back in reloads the complete GNOME Shell session.

## Advanced Administration, Underlying Settings & Managed Files

AnduinOS Appearance writes no proprietary configuration database—every control maps directly to standard GNOME GSettings schemas, `dconf` keys, or the GDM wallpaper tool so advanced users can inspect, script, or override settings cleanly from the terminal.

### Settings, Schemas & System Files Touched

| Area | Schema / Path | Keys / Files |
| --- | --- | --- |
| Color scheme, accent, icons & Shell theme | `org.gnome.desktop.interface`<br>`org.gnome.shell.extensions.user-theme` | `color-scheme`, `accent-color`, `gtk-theme`, `icon-theme`, `name` (automatically kept in sync for Fluent themes by `theme-sync.service`) |
| Window buttons & placement | `org.gnome.desktop.wm.preferences`<br>`org.gnome.mutter` | `button-layout` (`:minimize,maximize,close` or `close,minimize,maximize:`)<br>`center-new-windows` |
| Desktop layout & taskbar | `/org/gnome/shell/extensions/dash-to-panel/`<br>`/org/gnome/shell/extensions/arcmenu/` | `panel-positions`, `panel-sizes`, `panel-element-positions`, `dot-position`, `multi-monitors`, `intellihide`, `intellihide-use-pressure`, `group-apps`, `group-apps-use-launchers`<br>`menu-layout`, `menu-height`, `force-menu-location`, `menu-button-icon-size`, `show-activities-button` |
| Desktop icons (DING) | `org.gnome.shell.extensions.ding` | `show-home`, `show-trash`, `show-volumes`, `icon-size` (`small`, `standard`, `large`) |
| Window tiling | `org.gnome.shell.extensions.tiling-assistant` | `enable-layout-picker`, `enable-tiling-popup` |
| Panel & widget extensions | `org.gnome.shell` | `enabled-extensions`, `disabled-extensions` (manages `dash-to-panel@jderose9.github.com`, `arcmenu@arcmenu.com`, `blur-my-shell@aunetx`, `ding@rastersoft.com`, `simple-weather@romanlefler.com`, `network-stats@gnome.noroadsleft.xyz`) |
| Login screen (GDM) wallpaper | `/var/lib/anduinos-gdm3-wallpaper/anduinos-theme.gresource` | Updated via `pkexec anduinos-gdm-set-wallpaper --wallpaper <image> --output /var/lib/anduinos-gdm3-wallpaper/anduinos-theme.gresource` |
| Settings transfer & theme sync daemon | `~/.config/dconf/user`<br>`theme-sync.service` (user unit)<br>`~/.local/share/flatpak/extension/` | Export/import dumps or loads `/org/gnome/` as plain INI and saves an automatic pre-import safety backup before **Merge Import** or **Strict Restore**; `theme-sync.service` syncs Fluent accent variants and Flatpak GTK3 theme extensions. |

### Command-Line Equivalents

```bash title="Inspect and manage desktop appearance from the terminal"
# Inspect current theme, accent color, and window buttons
gsettings get org.gnome.desktop.interface color-scheme
gsettings get org.gnome.desktop.interface accent-color
gsettings get org.gnome.desktop.interface gtk-theme
gsettings get org.gnome.desktop.wm.preferences button-layout
gsettings get org.gnome.mutter center-new-windows

# Inspect taskbar sizes and enabled GNOME Shell extensions
dconf read /org/gnome/shell/extensions/dash-to-panel/panel-sizes
gnome-extensions list --enabled

# Export a readable backup of all GNOME settings
dconf dump /org/gnome/ > ~/AnduinOS-GNOME-settings.ini
```

For advanced launcher-file management, see [Manage App Icons](../../../Skills/System-Management/Manage-App-Icons.md).
