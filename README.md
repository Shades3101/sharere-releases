# Sharere

AirDrop-style file sharing between your own laptops: Windows, macOS and
Linux. Laptops on the same Wi-Fi find each other, you pair them once with a
6-digit code, and then drag files onto the other laptop. Transfers go
directly between the laptops, end-to-end encrypted, at full network speed.

This repository only holds the installers and update files. Installed
copies update themselves from here.

## Download

Open the [latest release](https://github.com/Shades3101/sharere-releases/releases/latest)
and pick the file for your computer:

| Computer | File |
|---|---|
| Windows | `Sharere_*_x64-setup.exe` |
| Mac with Apple silicon (M1 and later) | `Sharere_*_aarch64.dmg` |
| Mac with an Intel processor | `Sharere_*_x64.dmg` |
| Linux | `Sharere_*_amd64.AppImage` or `Sharere_*_amd64.deb` |

The installers aren't signed by Apple or Microsoft yet, so the first launch
needs one extra step:

- **macOS:** drag Sharere to Applications and open it. If macOS refuses,
  go to *System Settings › Privacy & Security* and click **Open Anyway**.
- **Windows:** if SmartScreen appears, click **More info › Run anyway**.

## Updates

From version 0.2.0 on, Sharere checks for updates every few hours and offers
**Update and restart**. Every update is verified against Sharere's signing
key before it's installed.

The `sharere-cli-*` files are the command-line tool, for scripts and speed
tests.
