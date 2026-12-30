# .NET

!!! tip "AnduinOS Verified App - Open Source"

    .NET is an AnduinOS verified app and it runs reliably on AnduinOS, with easy installation and automatic updates.

.NET is a free, cross-platform, open source developer platform for building many different types of applications.

First, add the .NET backports repository if you need older .NET releases on Ubuntu LTS bases:

```bash
if [[ "$(lsb_release -sc)" =~ ^(devel|jammy|noble|resolute)$ ]]; then
  sudo add-apt-repository ppa:dotnet/backports
fi
```

To install .NET 10 (included directly in AnduinOS 2 / Ubuntu 26.04 repositories), run:

```bash title=".NET 10 installation script"
sudo apt update
sudo apt install dotnet10
```

For earlier LTS/STS SDKs (such as .NET 8 or .NET 9) if not provided by your APT repositories, install them via `ppa:dotnet/backports` (when available for your suite) or Microsoft's official [`dotnet-install.sh`](https://learn.microsoft.com/en-us/dotnet/core/tools/dotnet-install-script) script.

That's it. You can now start using .NET on AnduinOS.

```bash
mkdir myapp
cd myapp
dotnet new console
dotnet run
```

## .NET Global tools

You may need to install some global tools to help you with your development. You can install them using the following command:

```bash
# Dotnet tools
function TryInstallDotnetTool {
  toolName=$1
  globalTools=$(dotnet tool list --global)

  if [[ $globalTools =~ $toolName ]]; then
    echo "$toolName is already installed. Updating it.." 
    dotnet tool update --global $toolName --interactive
  else
    echo "$toolName is not installed. Installing it.."
    if ! dotnet tool install --global $toolName --interactive ; then
      echo "$toolName failed to be installed. Trying updating it.."
      dotnet tool update --global $toolName --interactive
    fi
  fi
}

TryInstallDotnetTool "dotnet-ef"
TryInstallDotnetTool "Aiursoft.Static"
```
