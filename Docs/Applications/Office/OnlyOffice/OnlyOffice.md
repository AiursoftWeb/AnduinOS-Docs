# OnlyOffice

OnlyOffice is a free and open-source office suite that allows you to create, edit, and collaborate on documents, spreadsheets, and presentations. It is available for Windows, macOS, and Linux.

## Flatpak install (Recommended)

You can install OnlyOffice via Flatpak by running the following commands in your terminal:

```bash
flatpak install flathub org.onlyoffice.desktopeditors
```

## System install

To install OnlyOffice on Anduin, you can use the following command:

```bash title="Install OnlyOffice"
sudo install -d -m 0755 /usr/share/keyrings
curl -fsSL https://download.onlyoffice.com/GPG-KEY-ONLYOFFICE | gpg --dearmor | sudo tee /usr/share/keyrings/onlyoffice.gpg > /dev/null
sudo chmod 0644 /usr/share/keyrings/onlyoffice.gpg

echo 'deb [signed-by=/usr/share/keyrings/onlyoffice.gpg] https://download.onlyoffice.com/repo/debian squeeze main' | sudo tee /etc/apt/sources.list.d/onlyoffice.list > /dev/null

sudo apt-get update
sudo apt-get -y install onlyoffice-desktopeditors
```

That's it! You can now run OnlyOffice from your applications menu.