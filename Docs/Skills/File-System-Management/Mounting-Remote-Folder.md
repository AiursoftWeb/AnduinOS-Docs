# Mounting Remote Folders

This guide shows how to mount remote folders over SMB, NFS, WebDAV, SSHFS, and FTP on AnduinOS.

!!! tip "Preventing boot hangs on offline machines"

    Always include `_netdev,nofail,x-systemd.automount` on network mounts in `/etc/fstab` so your system still boots cleanly when the remote server is unreachable.

## SMB

Install `cifs-utils`:

```bash
sudo apt-get update
sudo apt-get install -y cifs-utils
```

Store your SMB credentials in a root-only file (`0600`) instead of placing plaintext passwords in world-readable `/etc/fstab`:

```bash
sudo tee /root/.smbcredentials > /dev/null << 'EOF'
username=USER
password=PASSWORD
EOF
sudo chmod 600 /root/.smbcredentials
```

Add the mount entry to `/etc/fstab` (replace `USER` and `GROUP` with your local Linux user/group):

```text
//SERVER/path /mnt/local_smb cifs credentials=/root/.smbcredentials,iocharset=utf8,vers=3.0,uid=USER,gid=GROUP,file_mode=0600,dir_mode=0700,_netdev,nofail,x-systemd.automount 0 0
```

Create the mount point and mount it:

```bash
sudo mkdir -p /mnt/local_smb
sudo systemctl daemon-reload
sudo mount /mnt/local_smb
ls /mnt/local_smb
```

!!! note "Wondering how to host a shared SMB folder?"

    Check out our guide on [Setting Up an SMB Share](../../Servicing/Samba/Samba.md) to learn how to host a shared folder on AnduinOS.

## NFS

Install `nfs-common`:

```bash
sudo apt-get update
sudo apt-get install -y nfs-common
```

Add the mount entry to `/etc/fstab`:

```text
SERVER:/path /mnt/local_nfs nfs defaults,_netdev,nofail,x-systemd.automount 0 0
```

Create the mount point and mount it:

```bash
sudo mkdir -p /mnt/local_nfs
sudo systemctl daemon-reload
sudo mount /mnt/local_nfs
ls /mnt/local_nfs
```

## WebDAV

Install `davfs2`:

```bash
sudo apt-get update
sudo apt-get install -y davfs2
```

Add the mount entry to `/etc/fstab` (store WebDAV credentials in `/etc/davfs2/secrets` with `0600` permissions):

```text
https://SERVER/path /mnt/local_webdav davfs rw,user,uid=USER,gid=GROUP,_netdev,nofail,x-systemd.automount 0 0
```

Create the mount point and mount it:

```bash
sudo mkdir -p /mnt/local_webdav
sudo systemctl daemon-reload
sudo mount /mnt/local_webdav
ls /mnt/local_webdav
```

## SSHFS

Install `sshfs`:

```bash
sudo apt-get update
sudo apt-get install -y sshfs
```

For interactive mounting:

```bash
mkdir -p ~/mnt_sshfs
sshfs USER@SERVER:/path ~/mnt_sshfs
```

For persistent mounting via `/etc/fstab` (configure SSH key authentication first):

```text
USER@SERVER:/path /mnt/local_sshfs fuse.sshfs defaults,allow_other,IdentityFile=/home/LOCAL_USER/.ssh/id_ed25519,_netdev,nofail,x-systemd.automount 0 0
```

```bash
sudo mkdir -p /mnt/local_sshfs
sudo systemctl daemon-reload
sudo mount /mnt/local_sshfs
ls /mnt/local_sshfs
```

## FTP

!!! warning "Plaintext protocol"

    Standard FTP transmits credentials and file contents unencrypted. Prefer **SSHFS / SFTP** whenever the remote server supports SSH.

Install `curlftpfs`:

```bash
sudo apt-get update
sudo apt-get install -y curlftpfs
```

Store FTP credentials in a `0600` `.netrc` file instead of passing `USER:PASSWORD` on the command line or in `/etc/fstab`:

```bash
cat << 'EOF' > ~/.netrc
machine SERVER
login USER
password PASSWORD
EOF
chmod 600 ~/.netrc
```

Mount interactively (credentials are read from `~/.netrc`):

```bash
mkdir -p ~/mnt_ftp
curlftpfs ftp://SERVER/path ~/mnt_ftp
```

For persistent mounting via `/etc/fstab` (copy the `0600` `.netrc` to `/root/.netrc` for root-managed mounts):

```text
curlftpfs#ftp://SERVER/path /mnt/local_ftp fuse rw,uid=USER,gid=GROUP,_netdev,nofail,x-systemd.automount 0 0
```

```bash
sudo mkdir -p /mnt/local_ftp
sudo systemctl daemon-reload
sudo mount /mnt/local_ftp
ls /mnt/local_ftp
```
