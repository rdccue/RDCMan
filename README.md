# RDCMan 3.23 Download for Windows (x64)

![version](https://img.shields.io/badge/version-3.23-00C853) ![platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0078D4) ![installer](https://img.shields.io/badge/installer-125_MB-informational) ![SHA-256](https://img.shields.io/badge/SHA--256-published-00a86b)

## Overview

RDCMan (Remote Desktop Connection Manager) organizes RDP connections into groups, shows live thumbnails of every session, and keeps credentials in one encrypted file.

<p align="center">
  <a href="https://download.sysinternals.com/files/RDCMan.zip" rel="nofollow">
    <img src="https://img.shields.io/badge/DOWNLOAD-RDCMan_3.23_%C2%B7_125_MB-00C853?style=for-the-badge&logo=windows&logoColor=white" alt="Download RDCMan">
  </a>
</p>

| Version | OS | License | Size | SHA-256 |
|---|---|---|---|---|
| 3.23 | Windows 11, Server 2016+ (x64) | Free (Microsoft Sysinternals) | 125 MB | Published in the release assets (`SHA256SUMS.txt`) |

## Description

The main window is a tree: groups on the left, sessions in the middle, thumbnails on the right when a group is selected. A group holds connection settings — server name, port, credential, gateway, display size — and children inherit them unless they override a value. Change the lab password in the parent group once, and every server below it picks up the new credential.

The `.rdg` file is the whole configuration: groups, servers, credentials, window layout. It can be saved to a share so a team works from one list, with the caveat that simultaneous edits overwrite each other.

| Feature | What it gives you |
|---|---|
| Group inheritance | Credentials and settings set once, applied down the tree |
| Live thumbnails | See every session in a group at a glance |
| Connect/disconnect group | Open or close all servers in a group with one command |
| Credential encryption | CryptProtectData for the current user, or an X509 certificate |
| Gateway support | RD Gateway settings per group or per server |
| Local resources | Drive, printer and clipboard redirection per entry |
| Save layout | Window positions restored on the next launch |

Version 3.x is a different line from the old 2.7 build that circulates on download sites. It targets Windows 11, handles current RDP security settings, and writes `.rdg` files that older versions cannot open. The upgrade path is one-way: open the old file in 3.x, save it under a new name, and keep the original until the new tree works. The first save writes a `.old` backup beside the file, which is a safety net rather than a migration tool.

## Works with

| | |
|---|---|
| Client OS | Windows 11 and newer |
| Server OS | Windows Server 2016 and newer |
| Architecture | x64 |
| RAM | 4 GB free for a large session tree |
| Disk | ~400 MB free for the archive and unpacked files |
| Network | TCP 3389 to the target, 443 for RD Gateway |
| Rights | Standard user; administrator only for first-run firewall prompts |
| Runtime | Self-contained; no separate .NET download |

## Install

1. Download `RDCMan.zip` and extract it to a folder such as `C:\Tools\RDCMan`.
2. Run `RDCMan.exe`. There is no installer and no service.
3. Create a group with **File → New → Group**, then add servers under it.
4. Open **Group properties → Logon Credentials** and store the account once for the whole group.
5. Save the file as `.rdg` on a local disk or a share, and keep a backup copy before editing from two machines.

The archive is self-contained: the runtime is inside, so a fresh Windows 11 machine needs no .NET installation.

## Silent install

There is no installer, so no MSI switches exist. Deploy by copying the unpacked folder:

```cmd
xcopy "\\share\tools\RDCMan" "%ProgramFiles%\RDCMan" /E /I /Y
```

To pre-seed a configuration, place the `.rdg` file next to the executable and open it with a command-line argument:

```cmd
RDCMan.exe "D:\Tools\RDCMan\lab.rdg"
```

For a locked-down fleet, copy the folder and the `.rdg`, then let the user open the file from a shortcut. Passwords stored with CryptProtectData are tied to the user profile, so a shared `.rdg` needs certificate-based encryption instead.

## Verify the download

```powershell
Get-FileHash .\RDCMan.zip -Algorithm SHA256
```

Compare with `SHA256SUMS.txt` in the release assets. The executables inside are signed by Microsoft; if the hash matches but SmartScreen still warns, check the signature under file properties before allowing it.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `.rdg` will not open | File written by a newer version | Update RDCMan; downgrades are not supported |
| Saved passwords fail on another PC | CryptProtectData is tied to the user and machine | Re-enter the password or switch to certificate encryption |
| Thumbnails stay black | Session minimized or GPU issue | Disable thumbnail previews for that group |
| “Access denied” on connect | Credential inherited from the wrong group | Override the credential on the server entry |
| App does not start on Windows 10 | 3.x requires Windows 11 | Use an older build on a separate machine |
| Slow startup with 100+ servers | Thumbnails opening all sessions | Turn off auto-connect for the group |

## FAQ

**Is RDCMan still maintained?**
Yes. The 3.x line is published on Microsoft Sysinternals and updated periodically; 3.23 is the current build.

**Can I use it on Windows 10?**
No. The 3.x client requires Windows 11. Older 2.x builds run on Windows 10 but are out of support and lack current RDP fixes.

**Where are passwords stored?**
Inside the `.rdg` file, encrypted with CryptProtectData for the current user or with an X509 certificate for sharing.

**Does it replace mstsc?**
It wraps the same RDP client and adds grouping, inheritance and thumbnails. A single ad-hoc connection is still faster in mstsc.

Extract the archive, open the `.rdg` file, and connect to the first server in the group.
