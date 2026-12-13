# 05 – Turning off SSH password logins

**Status:** Done  
**Date:** December 2026

## Goal

Make the server accept SSH logins only with my SSH key, so a password alone can't get anyone in.

## Why it matters for IT roles

Turning off password logins is one of the first hardening steps on any Linux server that's reachable over a network. It shuts out password-guessing attacks and is standard practice at most companies.

## What I used

- Ubuntu Server 26.04.1 with OpenSSH server
- The SSH key set up in [project 04](../04-ssh-keys/)
- Windows PowerShell on my main laptop to test

## Why I did it

In my words: "I wanted to secure this lab further and learn about cyber security. Passwords are easy to phish and discover. SSH keys are two keys: a private key that never leaves the device, and a public key."

Once the key worked, leaving password logins on was an open back door. Anyone who learned or guessed the password could still log in without the key.

## Setup steps

### 1. Make sure key login works first

Before changing anything, I confirmed I could log in with my key (it asks for the key's passphrase, not the server password). I kept that SSH window open the whole time and tested from a second window. If a change went wrong, I'd still have one session open to undo it, and the server's own keyboard as a backup.

### 2. Add a settings file

```bash
sudo nano /etc/ssh/sshd_config.d/00-no-passwords.conf
```

With these two lines:

```
PasswordAuthentication no
KbdInteractiveAuthentication no
```

- `PasswordAuthentication no` turns off the normal password login.
- `KbdInteractiveAuthentication no` turns off "keyboard-interactive" login, a second way SSH can ask for a password. With only the first line, SSH can still show a password prompt through this one, so both are needed.

**Why a separate file instead of editing the main one:** the main file, `/etc/ssh/sshd_config`, reads every `.conf` file in `sshd_config.d/` near its top. Keeping my change in its own file means:

- an Ubuntu update that replaces the main file won't wipe my change
- I can see all my changes at a glance, and undo one by deleting its file
- the `00-` at the start makes it load first. For most SSH settings the first value read wins, so another file that says `yes` (some installs add one) can't override mine.

### 3. Check the settings SSH will use

```bash
sudo /usr/sbin/sshd -T | grep -i passwordauthentication
sudo /usr/sbin/sshd -T | grep -i kbdinteractiveauthentication
```

- `sshd -T` reads all the SSH config files and prints the final settings, so it shows what SSH will actually use, not just what one file says.
- It needs the full path (`/usr/sbin/sshd`). Plain `sshd -T` gave an error asking for an absolute path.
- `grep -i` filters for the line I care about, ignoring upper and lower case.

Both showed `no`.

### 4. Restart SSH so it reads the new settings

The settings said `no`, but my test still asked for a password. SSH only reads its settings when it starts, so the old ones were still running. I rebooted the server. Restarting just the SSH service does the same thing without a reboot:

```bash
sudo systemctl restart ssh
```

### 5. Test both ways

From PowerShell on my laptop:

```powershell
ssh -o PubkeyAuthentication=no <username>@<server-address>
```

`-o PubkeyAuthentication=no` tells my laptop not to offer the key, so I see what someone without my key would see. It now says `Permission denied (publickey)`: the server only accepts keys.

Then a normal login:

```powershell
ssh <username>@<server-address>
```

This still works with my key and its passphrase.

## What broke and how I fixed it

| Problem | What I saw | Cause | Fix |
| --- | --- | --- | --- |
| `sshd -T` wouldn't run | Error asking for an absolute path | `sshd` has to be run by its full path for this check | Used `sudo /usr/sbin/sshd -T` |
| Still asked for a password | Settings showed `no`, but the test login asked for a password | SSH only reads its settings when it starts, so the old settings were still in use | Rebooted the server (`sudo systemctl restart ssh` also works) |

**What taught me the most:** the setup itself was pretty straightforward. The lesson was that a config file saying `no` doesn't mean the running service agrees. A service keeps the settings it started with until it's restarted, so always restart and then test the real behaviour.

## Result

The server only accepts SSH logins with my key. A login without the key is refused with `Permission denied (publickey)`.

## Skills used

- Linux server hardening
- SSH server configuration with drop-in files in `sshd_config.d`
- Checking a service's real settings with `sshd -T`
- Restarting a service with `systemctl` so changes take effect
- Testing a security change from both sides without locking myself out

## What I'd do differently or next

- [ ] Swap to my new router and document what breaks (planned on purpose as a learning exercise)
- [x] Set up a media server (Jellyfin instead of Plex, [project 07](../07-docker-and-jellyfin-media-stack/))
- [ ] Fix the server's keyboard layout
