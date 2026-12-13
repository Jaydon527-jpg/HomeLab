# 01 – Ubuntu Server install

**Status:** Done  
**Date:** December 2026

## Goal

Install Ubuntu Server 26.04.1 on an old laptop so it can run as my home lab server. The first thing it will host is a Plex media server.

This writeup covers getting the installer ready safely, installing Ubuntu Server, and fixing the disk error that made the installer crash.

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

### 4. Install Ubuntu Server

I booted the laptop from the USB using the HP boot menu (press Esc at startup, then F9 to pick the boot device) and went through the installer:

- **Network:** chose *Continue without network* and installed offline. The mirror check said it couldn't check the mirror with no network, which is expected offline, so I picked Done.
- **Ubuntu Pro:** skipped for now. I can turn it on later.
- **Proxy:** left blank, since my home network doesn't use one.
- **Disk:** *Use an entire disk*, which replaces Windows 11 on the laptop.
- **SSH:** ticked *Install OpenSSH server*, kept password login on, and didn't import any SSH keys yet.

**Why this matters:** Installing offline kept the install simple and showed which parts need the internet later. OpenSSH is what will let me run the server from my main laptop without a screen or keyboard plugged into it.

### 5. Fix the installer crash (the main troubleshooting story)

The installer crashed every time partway through the install. Here's how I tracked down the cause.

**Get a shell inside the installer.** I opened *Help* (top right, or F1) and picked *Enter shell*. Pressing Ctrl+Alt+F2 also opens a shell, and Ctrl+Alt+F1 goes back to the installer.

**Read the crash report.** The installer saved a crash report in `/var/crash/` (a file ending in `install_fail.crash`). I opened it in the pager (the scrolling text viewer) and searched it. Searching for `Traceback` found nothing useful.

**Separate the noise from the real error.** The report had an `ACPI BIOS Error ... AE_ALREADY_EXISTS` message. That turned out to be harmless HP firmware noise, a red herring. The real error was further in:

```text
failed attempt at wiping device /dev/sda2
```

The installer has to erase the old Windows drive before it installs, and something left on the drive (probably old Windows partition data) was blocking that erase.

**Confirm which drive is which before erasing anything.**

```bash
lsblk -o NAME,SIZE,TRAN,MODEL
```

- `lsblk` lists the drives and partitions the computer can see.
- `-o NAME,SIZE,TRAN,MODEL` shows each drive's name, size, connection type (`TRAN`, e.g. `usb` or `sata`) and model.

This showed that `sda` was the laptop's internal drive and `sdb` was my USB stick, so I knew which one was safe to wipe.

**Clear the drive by hand.**

```bash
sudo swapoff -a
sudo wipefs -af /dev/sda2
sudo wipefs -af /dev/sda
```

- `sudo` runs the command as an administrator.
- `swapoff -a` turns off swap (disk space used as extra memory). Swap was using the old partition, so turning it off unlocked it.
- `wipefs` erases the signatures that mark a drive or partition as formatted, so the installer sees it as blank.
- `-a` wipes all signatures it finds, and `-f` forces it even if the device looks busy.
- `/dev/sda2` is the partition the installer couldn't wipe, and `/dev/sda` is the whole laptop drive.

**The diagnostic commands at a glance**

| Command or key | What it does | Why it helped |
| --- | --- | --- |
| *Help* (F1) → *Enter shell*, or Ctrl+Alt+F2 | Opens a command line inside the installer (Ctrl+Alt+F1 goes back) | Let me look around while the installer was still running |
| Pager: `q`, `/word`, `n`, `G` | Quit, search for a word, jump to the next match, jump to the end | Let me search a long crash report instead of scrolling |
| `lsblk -o NAME,SIZE,TRAN,MODEL` | Lists every disk with its name, size, connection type and model | Confirmed `sda` was the laptop drive and `sdb` the USB before wiping anything |
| `sudo swapoff -a` | Turns off swap, which was using the old partition | Released the partition so it wasn't locked |
| `sudo wipefs -af /dev/sda2` | Erases the old filesystem signatures on that partition (`-a` all of them, `-f` force) | Cleared what the installer couldn't wipe |
| `sudo wipefs -af /dev/sda` | Erases the partition table signatures on the whole drive | Left the drive blank for a clean install |

**Reinstall.** I rebooted, ran the installer again with *Use an entire disk*, and it installed cleanly.

**Why this matters:** This is real-world troubleshooting. The lessons I'm taking from it:

- **Change one thing at a time,** so I know what actually fixed it.
- **Separate noise from the real error.** Logs are full of harmless warnings, and the first scary message isn't always the cause.
- **Verify the target before a destructive command.** `wipefs` erases data with no undo, so confirming `sda` versus `sdb` first protected my USB stick.

## What broke and how I fixed it

I'm new to shell commands, so my early errors were mostly formatting and syntax. The install crash was the bigger problem, and step 5 tells the full story.

| Problem | What I saw | Cause | Fix |
| --- | --- | --- | --- |
| Hash command wouldn't run | `ParserError: An expression was expected after '('` | I left out the brackets around `Get-Clipboard` | Wrote it as `(Get-Clipboard).Trim()` |
| Hash command failed on the file | `Cannot bind argument to parameter 'Path' because it is null` | The file path was missing | Put the full file path in quotes, using Tab to autocomplete the file name |
| Installer crashed every time | Crash report with `failed attempt at wiping device /dev/sda2` | Leftover data on the old Windows drive blocked the installer's erase | Checked drives with `lsblk`, cleared them with `wipefs`, then reinstalled (step 5) |

**Why this matters:** Most troubleshooting starts with reading the error. PowerShell errors show the line and character position, with a `~` marker under the problem, and the error type (like `ParserError`) says what kind of mistake it is.

## Result

The Ubuntu ISO is verified, the Etcher installer is verified, and I have a bootable Ubuntu Server USB drive, validated by Etcher, which I used for the install.

Ubuntu Server 26.04.1 is now installed on the laptop, with OpenSSH server included. It hasn't been connected to the network yet, so there's no Wi-Fi, no updates and no SSH login so far.

## Skills used

- File integrity checks with SHA256 hashes
- Digital signature checks with `Get-AuthenticodeSignature`
- PowerShell basics: `Get-FileHash`, `Get-Clipboard`, quoting paths, Tab completion
- Reading and fixing PowerShell errors
- PowerShell shortcuts: Home, End and Ctrl+R (search command history)
- Creating bootable install media with Etcher
- Booting from USB and installing Ubuntu Server
- Reading crash reports and telling harmless warnings from the real error
- Linux disk tools: `lsblk`, `swapoff`, `wipefs`

## Next steps (not done yet)

- [x] Connect once by ethernet cable to install the Wi-Fi package and updates ([project 02](../02-network-and-wifi/))
- [x] Set up Wi-Fi with netplan ([project 02](../02-network-and-wifi/))
- [x] Give the server an address that doesn't change: the router couldn't reserve one for a guest device, so I set a static IP instead ([project 03](../03-ssh-and-static-ip/))
- [x] Connect to the server over SSH from my main laptop ([project 03](../03-ssh-and-static-ip/))
- [x] Set up SSH keys instead of relying on password login ([project 04](../04-ssh-keys/))
- [x] Set up a media server (Jellyfin instead of Plex, [project 07](../07-docker-and-jellyfin-media-stack/))
- [ ] Turn on Ubuntu Pro later
- [ ] Install PowerShell 7 on my main laptop and turn on predictive suggestions to help with formatting:

```powershell
Set-PSReadLineOption -PredictionSource History -PredictionViewStyle ListView
```
