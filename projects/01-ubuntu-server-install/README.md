# 01 – Ubuntu Server install

**Status:** In progress (bootable USB ready, install not done yet)  
**Date:** December 2026

## Goal

Install Ubuntu Server 26.04.1 on an old laptop so it can run as my home lab server. The first thing it will host is a Plex media server.

This first part covers getting the installer ready safely: downloading Ubuntu, checking that the download is genuine, checking the flashing tool, and making a bootable USB drive.

## Why it matters for IT roles

IT teams install and rebuild operating systems all the time, and they check that installers are genuine before using them. Verifying files, reading error messages and writing an OS image to a drive are everyday help desk and sysadmin tasks.

## What I used

- Ubuntu Server 26.04.1 (`ubuntu-26.04.1-live-server-amd64.iso`)
- The official SHA256 hashes Ubuntu publishes (`SHA256SUMS` on releases.ubuntu.com)
- Windows PowerShell on my main laptop
- balenaEtcher to flash the USB drive
- A USB drive

## Steps

### 1. Verify the Ubuntu download with a SHA256 checksum

I calculated the SHA256 hash of the ISO I downloaded and compared it with the official hash Ubuntu publishes. I copied the official hash from `SHA256SUMS`, then ran this in PowerShell:

```powershell
(Get-FileHash "<path to ubuntu-26.04.1-live-server-amd64.iso>").Hash -eq (Get-Clipboard).Trim()
```

It returned `True`, so my file matches the official one exactly.

**Why this matters:** Malware hidden in downloads is common, so checking the file is basic due diligence. A matching hash proves the file wasn't corrupted or tampered with on the way to me. It was also a good first step into security.

### 2. Verify the Etcher download with its digital signature

For the Etcher installer I used a different method. Instead of comparing a hash, I checked the file's digital signature:

```powershell
Get-AuthenticodeSignature "<path to the Etcher installer>"
```

The status came back `Valid`.

**Why this matters:** A checksum and a signature are two different checks. A checksum confirms the file matches a published hash. A digital signature confirms the file was signed by its publisher and hasn't been changed since, with no hash lookup needed. Windows apps are usually signed, so this is the quicker check for them.

### 3. Flash the bootable USB with Etcher

I used Etcher to write the Ubuntu ISO to the USB drive. Before pressing Flash, I manually checked which drive Etcher was targeting, because Etcher wipes the drive it writes to. The flash completed, and Etcher's validation check afterwards passed.

**Why this matters:** Copying and pasting the ISO onto a USB drive doesn't work. Etcher writes the image in a way a computer can read and start from. Checking the target drive first protects against wiping the wrong disk, which is one of the easiest mistakes to make with this kind of tool. Etcher's validation reads the drive back after writing to confirm it matches the image, so a pass means the USB isn't corrupted.

## What broke and how I fixed it

I'm new to shell commands, so my errors were mostly formatting and syntax.

| Problem | What I saw | Cause | Fix |
| --- | --- | --- | --- |
| Hash command wouldn't run | `ParserError: An expression was expected after '('` | I left out the brackets around `Get-Clipboard` | Wrote it as `(Get-Clipboard).Trim()` |
| Hash command failed on the file | `Cannot bind argument to parameter 'Path' because it is null` | The file path was missing | Put the full file path in quotes, using Tab to autocomplete the file name |

**Why this matters:** Most troubleshooting starts with reading the error. PowerShell errors show the line and character position, with a `~` marker under the problem, and the error type (like `ParserError`) says what kind of mistake it is.

## Result

The Ubuntu ISO is verified, the Etcher installer is verified, and I have a bootable Ubuntu Server USB drive, validated by Etcher, ready for the install.

## Skills used

- File integrity checks with SHA256 hashes
- Digital signature checks with `Get-AuthenticodeSignature`
- PowerShell basics: `Get-FileHash`, `Get-Clipboard`, quoting paths, Tab completion
- Reading and fixing PowerShell errors
- PowerShell shortcuts: Home, End and Ctrl+R (search command history)
- Creating bootable install media with Etcher

## Next steps (not done yet)

- [ ] Boot the home lab laptop from the USB using its boot menu key
- [ ] Install Ubuntu Server 26.04.1, ticking **Install OpenSSH server**, on a wired (ethernet) connection if possible
- [ ] Set a DHCP reservation in my router so the server keeps the same address
- [ ] Connect to the server over SSH from my main laptop
- [ ] Install Plex
- [ ] Install PowerShell 7 on my main laptop and turn on predictive suggestions to help with formatting:

```powershell
Set-PSReadLineOption -PredictionSource History -PredictionViewStyle ListView
```
