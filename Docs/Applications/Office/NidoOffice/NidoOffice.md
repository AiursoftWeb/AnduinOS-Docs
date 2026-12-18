# NidoOffice

NidoOffice is a local-first desktop office suite for Word (`.docx`), Excel (`.xlsx`), PowerPoint (`.pptx`), PDF (with offline OCR and PKCS#11 USB Token digital signatures), Markdown, and HTML. It uses a byte-preserving OOXML engine, a native Rust spreadsheet calculator, and includes a built-in CLI and MCP server for local AI workflows. The Standard Edition is free for personal, educational, and commercial use with zero telemetry and no account required.

## System install (`.deb` — Recommended)

NidoOffice publishes official `amd64` and `arm64` `.deb` packages via [GitHub Releases](https://github.com/stevedat/nidooffice-releases/releases/latest) with evergreen download links:

```bash title="Install NidoOffice (x86_64 / amd64)"
wget https://github.com/stevedat/nidooffice-releases/releases/latest/download/NidoOffice-linux-x64.deb -O /tmp/nidooffice.deb
sudo apt install /tmp/nidooffice.deb -y
rm -f /tmp/nidooffice.deb
```

On ARM64 hardware:

```bash title="Install NidoOffice (ARM64)"
wget https://github.com/stevedat/nidooffice-releases/releases/latest/download/NidoOffice-linux-arm64.deb -O /tmp/nidooffice.deb
sudo apt install /tmp/nidooffice.deb -y
rm -f /tmp/nidooffice.deb
```

!!! note "Updating NidoOffice"

    To upgrade to a newer release, re-run the install commands above, or check [NidoOffice Releases](https://github.com/stevedat/nidooffice-releases/releases) for SHA-256 checksums (`SHA256SUMS.txt`).

## AppImage install (Portable)

If you prefer a portable self-contained executable without system-wide installation:

```bash title="Run NidoOffice AppImage (x86_64)"
wget https://github.com/stevedat/nidooffice-releases/releases/latest/download/NidoOffice-linux-x64.AppImage -O NidoOffice.AppImage
chmod +x NidoOffice.AppImage
./NidoOffice.AppImage
```

## Optional CLI & MCP integration

After installing the `.deb` package, you can expose the `nidooffice` command-line tool on your `PATH`:

```bash
/opt/NidoOffice/resources/cli/nidooffice install-cli
```

For more documentation, language settings (22 languages including English, Chinese, Vietnamese, Japanese, Korean, German, French, and Spanish), and release notes, visit [office.nido-holdings.com](https://office.nido-holdings.com).
