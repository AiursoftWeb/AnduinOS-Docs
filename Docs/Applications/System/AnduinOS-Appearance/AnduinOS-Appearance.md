# AnduinOS Appearance

AnduinOS Appearance configures the desktop theme, accent color, wallpaper, taskbar layout, panel widgets, desktop icons, login-screen wallpaper, and settings backup without requiring users to edit GNOME Shell extension preferences individually.

Open **Control Panel → Appearance → AnduinOS Appearance Settings**, or open the application menu and search for **AnduinOS Appearance**. The split-view sidebar organizes controls into five sections: **Theme & Wallpaper**, **Desktop Layout**, **Taskbar**, **Desktop & Windows**, and **Backup & Advanced**.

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

Open **Desktop & Windows** to configure desktop icon visibility (files in your `Desktop` folder and pinned `.desktop` launchers), window title-bar buttons, and related desktop behaviors.

## Theme, accent color, and wallpapers

Open **Theme & Wallpaper** to switch between **Light** and **Dark** appearance cards (synchronized with the Fluent shell theme), pick one of the nine GNOME accent colors, select an application icon pack, or change the **Desktop Wallpaper** and **Login Screen Wallpaper** (GDM).

Applying a login-screen wallpaper requires administrator authentication because the GDM theme is shared by all users. Use an image that remains readable behind the login controls. The desktop wallpaper and the login-screen wallpaper are separate settings; changing one does not automatically replace the other.

## Light and dark themes in Flatpak applications

AnduinOS automatically exposes the selected host GTK3 theme to Flatpak GTK3 applications. When you switch between light and dark appearance, newly opened compatible Flatpak applications should follow the same choice without a manual Flatpak override.

The `anduinos-theme-sync` user service provides this bridge. It does not force a theme through the global `GTK_THEME` environment variable and leaves unrelated user-defined Flatpak overrides unchanged.

GTK4 and libadwaita applications follow the standard desktop appearance portal instead. Qt applications, websites, and applications with their own theme selector may use separate settings and are not controlled by the GTK3 bridge.

If a compatible Flatpak application keeps the old theme, close every window belonging to that application and open it again. You can inspect the bridge with:

```bash title="Check Flatpak GTK3 theme synchronization"
systemctl --user status theme-sync.service
```

## Backup and advanced settings

The **Backup & Advanced** page lets you **Export GNOME settings** to an `.ini` file, **Import GNOME settings** on another session or installation, reset desktop appearance defaults, or jump directly to **GNOME Tweaks** and **Extension Manager** when you need fine-grained control beyond the built-in switches.

If the panel disappears or an extension behaves unexpectedly, reopen AnduinOS Appearance, restore the intended layout under **Desktop Layout**, and verify that the required extension is enabled. Signing out and back in reloads the complete GNOME Shell session.

For advanced launcher-file management, see [Manage App Icons](../../../Skills/System-Management/Manage-App-Icons.md).
