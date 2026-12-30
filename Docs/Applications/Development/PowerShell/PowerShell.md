# PowerShell

PowerShell is a task automation and configuration management framework from Microsoft, consisting of a command-line shell and associated scripting language. Initially a Windows component only, known as Windows PowerShell, it was made open-source and cross-platform on 18 August 2016 with the introduction of PowerShell Core. The former is built on the .NET Framework, the latter on .NET Core.

To install PowerShell on AnduinOS, follow Microsoft's [official PowerShell Linux installation guide](https://learn.microsoft.com/en-us/powershell/scripting/install/installing-powershell-on-ubuntu) (or install via the .NET SDK global tool `dotnet tool install --global PowerShell`).

If you install an upstream `.deb` package built for an older Ubuntu release that depends on an older `libicu` SONAME (for example `libicu70`), check your installed version with `apt-cache search '^libicu[0-9]+$'` (on Ubuntu 26.04 / AnduinOS 2 this is `libicu78`):

```bash
sudo apt-get update
sudo apt-get install -y libicu78
```

Download the release `.deb` from [PowerShell GitHub Releases](https://github.com/PowerShell/PowerShell/releases) (save it as `ms-powershell.deb`), then update the `Depends` field if needed:

```bash
mkdir -p pwsh-extract
dpkg-deb -R ms-powershell.deb pwsh-extract/
# Replace the old libicuXX entry in pwsh-extract/DEBIAN/control with libicu78
vim pwsh-extract/DEBIAN/control
dpkg-deb -b pwsh-extract/ modified-pwsh.deb
sudo dpkg -i modified-pwsh.deb
```

Then run PowerShell by typing `pwsh` in the terminal.