# AnduinOS Welcome Center

AnduinOS Welcome Center introduces the most useful desktop choices after installation. It opens automatically for a new user and remains available as **AnduinOS Welcome** in the application menu, so you can revisit the pages later.

The Welcome Center is not the operating-system installer. It works inside an already installed user session and applies only the choices you make there.

![Welcome Home page in AnduinOS Welcome Center](images/welcome-center/welcome-home.png)

The collapsible sidebar on the left tracks your progress across six stages—**Welcome & Network**, **Appearance & System**, **Drivers & Compatibility**, **Productivity & Tools**, **Privacy & Community**, and **All Set**—and lets you jump directly between available stages. The exact set of pages adapts to network connectivity, language, CPU architecture, and Secure Boot state.

## Choose the desktop appearance

**Define Your Visual Order** applies the first desktop choices immediately:

- light or dark appearance;
- the primary display's supported scaling, with a **Recommended** choice when the display provides suitable information;
- Classic or Modern taskbar layout; and
- whether the virtual-desktop switch button appears on the taskbar.

Opening the page does not change display scaling. Selecting a scale applies it while preserving the display resolution; screens without usable physical dimensions may not have a recommendation.

![Welcome Center appearance page showing display scaling, a recommended scale, and taskbar layout controls](images/welcome-center/visual-order.png)

These are not one-time decisions. You can later use [AnduinOS Appearance](../AnduinOS-Appearance/AnduinOS-Appearance.md) for additional layouts, taskbar positions, panel widgets, desktop icons, and sign-in-screen appearance.

## Select local system policies

**Digital Sovereignty, Under Your Control** offers three choices:

- **Network Firewall (UFW)** controls inbound network protection.
- **Location Access** allows applications such as Weather and Clocks to request approximate location.
- **Auto Sleep** controls automatic suspend while the computer is idle.

![Welcome Center policy page with Firewall, Location Access, and Auto Sleep controls](images/welcome-center/digital-sovereignty.png)

The switches change real system or user settings; they are not merely preferences for the Welcome Center. A system-level change can request administrator authorization.

## Verify Secure Boot trust

Secure Boot trust verification and MOK certificate management now live permanently in **Driver Center → Secure Boot** (see the [Driver Center Guide](../Driver-Center/Driver-Center.md)).

![Secure Boot trust fully established in AnduinOS Driver Center](../Driver-Center/images/driver-center-secure-boot.png)

A healthy state confirms that:

- UEFI Secure Boot is active;
- the machine has a local MOK certificate;
- the certificate is enrolled in the machine's MOK trust store; and
- third-party driver modules are signed and ready to load.

If enrollment or repair is still needed, follow the actions offered in **Driver Center → Secure Boot** and complete the firmware-side enrollment during restart. See the [Secure Boot Guide](../../../Install/First-Boot-For-Secure-Boot.md) for the exact MOK process.

## Check hardware drivers

**Configure Hardware Drivers?** provides a direct entry into [AnduinOS Driver Center](../Driver-Center/Driver-Center.md). Opening Driver Center does not install a driver automatically. It lets you inspect graphics, audio, printing, Xbox controller, firmware, DKMS, and Secure Boot health before choosing an action.

This page is always offered, even when the computer currently needs no additional driver. Select **Skip** when you prefer to inspect hardware later.

## Decide whether to enable Windows compatibility

On supported non-ARM systems, **Run Windows Apps, with ease** offers to install Bottles from Flathub. This download is optional and can be skipped without affecting native AnduinOS applications.

If Bottles is already present, the page offers **Configure Bottles** instead. Installing Bottles here prepares the main compatibility application; [Windows EXE Runner](../Windows-EXE-Runner/Windows-EXE-Runner.md) completes its own reusable bottle setup when you first open a Windows executable.

ARM64 systems omit this page because the normal Bottles workflow targets x86 Windows programs.

## Learn the desktop shortcuts

**The Magic at Your Fingertips** presents common AnduinOS shortcuts, including:

- <kbd>Super</kbd> + <kbd>Shift</kbd> + <kbd>S</kbd> for screenshots;
- <kbd>Super</kbd> + <kbd>G</kbd> for screen recording;
- <kbd>Super</kbd> + <kbd>E</kbd> for Files;
- <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>T</kbd> for Terminal;
- <kbd>Super</kbd> + <kbd>V</kbd> for clipboard history;
- <kbd>Super</kbd> + <kbd>U</kbd> for network statistics; and
- <kbd>Super</kbd> + arrow keys for window placement.

The page only teaches the shortcuts; it does not silently replace custom bindings. See [Keyboard Shortcuts](../../../Install/Keyboard-Shortcuts.md) for the complete reference.

## Discover applications

**Productive From Day One** presents a curated set of browsers, developer tools, communication clients, office applications, media tools, and creative software. Selecting an application opens its detail page in **Software** (GNOME Software); it does not install every recommendation automatically.

When you open this page with an active Internet connection, Welcome Center automatically refreshes the system Flathub catalog in the background (`flatpak --system update --appstream --noninteractive flathub`, authorized silently for active local sessions via Polkit's `org.freedesktop.Flatpak.appstream-update` rule) so fresh installations do not encounter missing-reference errors when installing Flathub applications such as Steam. A compact spinner (**Fetching app list…**) appears at the top of the page without blocking navigation and disappears automatically once the catalog under `/var/lib/flatpak/appstream/flathub` and the remote OSTree summary are updated. If the refresh fails (for example, due to an unreachable mirror or captive portal), the top bar turns red with a **Retry** button; power users can inspect or run the refresh manually with:

```bash
flatpak --system update --appstream -v flathub
```

The list can include region-specific applications. For example, Simplified Chinese users can see WeChat, QQ, and WPS Office alongside the general recommendations. Already installed Flatpak applications are marked accordingly.

This page requires an Internet connection and disappears from the current run after you choose **Continue Offline**.

## Control your computer with natural language

Starting with AnduinOS 2.0.5, **Control Your Computer with Natural Language** follows the application recommendations. Its cards offer optional coding agents that can help with projects through natural-language instructions. You can continue setup without installing one.

![Welcome Center coding-agent cards with their logos, descriptions, and installation status in dark appearance](images/welcome-center/coding-agents.png)

The recommendations depend on the current language:

- **Mainland Simplified Chinese (`zh_CN`):** Kimi Code, DeepSeek Harness, GLM through OpenCode, MiniMax Code, Qwen Code, and CodeBuddy Code.
- **Other languages:** OpenCode (recommended), Claude Code, Codex, GitHub Copilot, Antigravity, and Grok Build.

Select a **Not installed** card to review the installation confirmation. The installer downloads and runs third-party software with your account permissions and may change your user environment. Coding agents can read and modify files, run commands, and send project data to their provider. Review the warning before agreeing, and use agents only in projects you trust.

After confirmation, an indeterminate progress bar remains visible while installation runs. Expand **Advanced Output** to inspect the actual installation command and its output. Navigation and window closing are disabled during installation; wait for it to finish before continuing. A failed installation retains its output and lets you select the card again to retry.

An **Installed** card opens the agent in a new terminal window. DeepSeek Harness uses a local web interface. Its confirmation also explains that, if a compatible Node.js and npm are missing, installation prepares nvm and the latest Node.js release for your user account. The GLM card shares the OpenCode client; select **Z.AI** when configuring its model provider.

After a successful installation through Welcome Center, the agent also appears in your application menu with the same name and logo as its card. Search for it in the Start menu to open a new terminal window, or pin it to the taskbar for later. These shortcuts belong to your account and are stored in `$XDG_DATA_HOME/applications` (normally `~/.local/share/applications`). The shortcut creation command and its output appear in **Advanced Output**.

Provider sign-in or an API key may still be required after installation, and provider charges may apply. The Welcome Center does not collect or store those credentials. Like the application recommendations, this page requires an Internet connection and is omitted after **Continue Offline**.

## Conditional pages

Welcome Center can also show pages for:

- connecting to Wi-Fi or continuing offline;
- opening Driver Center;
- configuring the mainland-China Flathub mirror;
- preparing Bottles for Windows applications on supported architectures;
- learning keyboard shortcuts;
- discovering recommended applications;
- optionally installing coding agents;
- reviewing privacy choices; and
- finding AnduinOS community and support resources.

ARM64 systems omit the Bottles page because the supported Bottles workflow is intended for x86 Windows applications. Network-dependent pages are removed after **Continue Offline**, while local appearance, privacy, security, and help pages remain available.

For software sources, local network discovery, command predictions, and backup tools, see [Control Panel](../Control-Panel/Control-Panel.md).

## Finish or return later

The final page closes first-run setup and starts the normal desktop session.

![All Set page at the end of AnduinOS Welcome Center](images/welcome-center/all-set.png)

Selections made on earlier pages have already been applied; **Finish** does not batch them into a second operation. To review the guide later, search for **AnduinOS Welcome** in the application menu or run:

```bash
anduinos-oobe
```
