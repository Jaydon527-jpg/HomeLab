# 06 – Keeping the server running with the lid closed

**Status:** Done  
**Date:** December 2026

## Goal

Keep the server running even when the laptop's lid is closed.

## Why it matters for IT roles

A server has to stay up whether anyone is looking at it or not. Changing how the system handles power events is everyday Linux admin work, and it uses the same "drop-in settings file" pattern as [project 05](../05-turn-off-password-logins/).

## What I used

- Ubuntu Server 26.04.1 on the lab laptop
- SSH from my main laptop

## Why this was needed

By default a laptop goes to sleep when the lid closes. For a server that means it drops off the network, so SSH and anything else running on it (like Plex later) stop working.

## Setup steps

All done over SSH.

### 1. Make a folder for my settings

```bash
sudo mkdir -p /etc/systemd/logind.conf.d
```

`logind` is the part of Ubuntu that handles the power button, the lid and logins. Its main settings file is `/etc/systemd/logind.conf`, and it also reads any `.conf` file in this folder. `-p` makes the folder only if it isn't there yet.

**Why a separate file:** an Ubuntu update can replace the main file, but it won't touch my own file in this folder. Same idea as the SSH settings in project 05.

### 2. Write the lid settings

```bash
printf '[Login]\nHandleLidSwitch=ignore\nHandleLidSwitchExternalPower=ignore\nHandleLidSwitchDocked=ignore\n' | sudo tee /etc/systemd/logind.conf.d/lid.conf
```

- `printf` prints the text, and `\n` starts a new line.
- `| sudo tee <file>` writes that text into the file with admin rights. (`sudo` on its own doesn't apply to a `>` redirect, so `tee` is the usual way to write a protected file in one line.)

The file ends up as:

```ini
[Login]
HandleLidSwitch=ignore
HandleLidSwitchExternalPower=ignore
HandleLidSwitchDocked=ignore
```

- `[Login]` is the section logind reads these settings from.
- `HandleLidSwitch=ignore` covers running on battery.
- `HandleLidSwitchExternalPower=ignore` covers being plugged in.
- `HandleLidSwitchDocked=ignore` covers being docked or connected to an external screen.

Setting all three means the lid does nothing, whatever the laptop is plugged into.

### 3. Reboot so the setting takes effect

```bash
sudo reboot
```

logind only reads its settings when it starts, the same as SSH in project 05. The reboot ends my SSH session, so I waited about a minute and connected again.

### 4. Test it

Close the lid, wait a minute, then SSH in from my main laptop. If it connects, the server stayed awake.

## Things to keep in mind

- **Keep it plugged in.** With the lid closed it's easy to forget the battery is draining.
- **Give it airflow.** A closed laptop runs warmer, so don't leave it on a bed or in a closed cabinet.

## Result

The server is set to keep running with the lid closed, so it can sit closed like a normal server.

## Skills used

- Changing system power behaviour with systemd-logind
- Drop-in config files in a `.conf.d` folder
- Writing a protected file in one line with `printf` and `sudo tee`
- Rebooting remotely and reconnecting over SSH

## What I'd do differently or next

- [ ] Swap to my new router and document what breaks (planned on purpose as a learning exercise)
- [x] Set up a media server (Jellyfin instead of Plex, [project 07](../07-docker-and-jellyfin-media-stack/))
