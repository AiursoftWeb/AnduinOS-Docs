![AnduinOS Logo](./Assets/logo.svg){ align=right, width=100 }

# AnduinOS

This is the official repository for AnduinOS documentation.

[Download AnduinOS (ISO)](https://www.anduinos.com/#download-links){ .md-button .md-button--primary }

!!! tip "Need a quick answer while reading?"
    Click **Docs Assistant** in the bottom-right corner on any page to ask questions in plain language—no sign-in required. Every answer is grounded in official documentation with clickable source citations.

## Choose your AnduinOS version

AnduinOS is available in two version branches: LTS and Standard. The LTS version is recommended for most users, while the Standard version is recommended for developers and tech enthusiasts.

To view current version release schedules, see the [AnduinOS Version Release Schedule](https://www.anduinos.com/HistoryBuilds.html).

If you are looking for optional extras such as disk encryption, the Independent Recovery Environment, offline update packages, extra wallpapers, official support, or the 30-day Public Preview, see [AnduinOS Pro](./AnduinOS-Pro.md).

## What is AnduinOS?

AnduinOS is a modern Linux distribution built and maintained by **[AIURSOFT LIMITED](https://github.com/AiursoftWeb)**. AnduinOS is a custom Ubuntu-based Linux distribution that offers a familiar and easy-to-use experience for anyone moving to Linux.

If you are already familiar with Ubuntu and want a technical breakdown of where AnduinOS behaves differently—covering the installer, Snap blocking, Flatpak, Btrfs snapshots, Dracut, GRUB/Secure Boot, Zram, `uresourced`, and sysctl defaults—see [Differences from Ubuntu](./Differences-From-Ubuntu.md) or explore [Under the Hood](https://www.anduinos.com/under-the-hood).

## How to install AnduinOS?

To install AnduinOS, start with the [Download AnduinOS](./Install/Download-AnduinOS.md) and [Install AnduinOS from USB](./Install/Install-AnduinOS-From-USB.md) guides (or read [Switch from Windows](./Install/Switch-From-Windows.md) if you are migrating from Windows).

## What needs to be done after installing AnduinOS?

After installing AnduinOS, you may want to review the following guides:

* [Select best apt source](./Install/Select-Best-Apt-Source.md)
* [Install drivers](./Install/Install-Drivers.md)
* [Mount second disk](./Install/Mount-Second-Disk.md)
* [Update your system](./Install/Update-Your-System.md)
* [Update firmware](./Install/Upgrade-Firmware.md)
* [Configure power settings](./Install/Configure-Power-Settings.md)
* [Try On-device AI (Why AI & Offline Voice Typing)](./Applications/System/Control-Panel/Control-Panel.md#on-device-ai)
* [Install applications](./Applications/Introduction.md)

## How to install applications on AnduinOS?

To install applications on AnduinOS, follow the instructions in the [Applications Guide](./Applications/Introduction.md).

## How to use AnduinOS to host other services?

To host services on AnduinOS, follow the instructions in the [Servicing Guide](./Servicing/Introduction.md).

## How to build and distribute Debian packages?

The [Apkg guide](./Apkg/Introduction.md) explains how to turn your scripts or applications into Debian packages, develop AnduinOS packages, host your own signed APT repository, and publish updates through CI. Local package development does not require an Apkg server.

## Where to get the source code of AnduinOS?

AnduinOS 2 is developed across a layered architecture. Pick the repository that matches what you want to work on:

* **[AnduinOS-2](https://github.com/AiursoftWeb/AnduinOS-2)** — The core build system: the `debootstrap` + `chroot` pipeline, ISO assembly, and the declarative specification that defines the operating system itself.
* **[AnduinOS-Packages](https://github.com/AiursoftWeb/AnduinOS-Packages)** — The modular `.deb` packages that control the desktop experience, system behavior, and branding. If you want to improve the UI, tweak a system default, or fix a desktop integration, this is where you send your PR.

1.x source remains available at the [GitHub Repository](https://github.com/anduin2017/anduinos).

## Discuss with other AnduinOS users

To discuss with other AnduinOS users or follow project updates, join our community and official channels:

* [AnduinOS Official Website](https://www.anduinos.com/) · [Under the Hood](https://www.anduinos.com/under-the-hood) · [AnduinOS Pro](https://www.anduinos.com/pro) · [Licensing Center](https://licenses.anduinos.com/)
* [Official News & Updates](https://news.aiursoft.com/)
* [Discord](https://discord.gg/YGBzvmyBrR)
* [GitHub Discussions](https://github.com/Anduin2017/AnduinOS/discussions)
* [Reddit (Community-run)](https://reddit.com/r/AnduinOS/)
* [X (Twitter)](https://x.com/anduin17)
* [LinkedIn (AIURSOFT LIMITED)](https://www.linkedin.com/company/aiursoft-limited/)
* [Stoat](https://stt.gg/dPwPs8e6)
* [Mastodon (Community-run)](https://mastodon.social/@AnduinOS)

## Copyright

This program is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version.

This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the GNU General Public License for more details.

You should have received [a copy of the GNU General Public License](https://www.gnu.org/licenses/) along with this program. If not, see <https://www.gnu.org/licenses/>.
