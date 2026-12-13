# 04 – SSH keys

**Status:** Done  
**Date:** December 2026

## Goal

Log in to my server from my main laptop with an SSH key instead of a password.

## Why it matters for IT roles

Admins log in to servers with keys every day, and many companies turn password logins off completely. Knowing how a key pair works, and how to fix a key that's being ignored, is basic Linux admin work.

## What I used

- Windows PowerShell on my main laptop (OpenSSH client is built in)
- Ubuntu Server 26.04.1 on the lab server, with OpenSSH server
- The SSH connection and static IP from [project 03](../03-ssh-and-static-ip/)

## Why a key instead of a password

In my words: a key is safer "because it exists in two different places." The private half stays on my laptop and never leaves it. The public half sits on the server. To log in you need the private half, so someone who only knows the server's address has nothing to guess. A password can be guessed or stolen, and the server will keep accepting guesses.

## Setup steps

### 1. Make the key pair on my laptop

In PowerShell:

```powershell
ssh-keygen -t ed25519
```

- `ssh-keygen` makes a new key pair.
- `-t ed25519` picks the key type. Ed25519 keys are short, fast and currently recommended.

It asks three things:

1. **Where to save the file:** press Enter to keep the default (`C:\Users\<you>\.ssh\id_ed25519`).
2. **Passphrase:** a password that protects the private key itself, so a stolen laptop file is useless on its own.
3. **Passphrase again:** to confirm it.

This makes two files in the `.ssh` folder: `id_ed25519` (the private key, never share it) and `id_ed25519.pub` (the public key, safe to copy to servers).

### 2. Copy the public key to the server

Still in PowerShell on the laptop, not inside an SSH session:

```powershell
type $env:USERPROFILE\.ssh\id_ed25519.pub | ssh <username>@<server-address> "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```

What each part does:

- `type $env:USERPROFILE\.ssh\id_ed25519.pub` prints my public key.
- `|` passes that text into the next command.
- `ssh <username>@<server-address> "..."` logs in once with my password and runs the commands in quotes on the server.
- `mkdir -p ~/.ssh` makes the `.ssh` folder in my home folder if it isn't there yet.
- `chmod 700 ~/.ssh` lets only my user open that folder.
- `cat >> ~/.ssh/authorized_keys` adds the key to the end of the list of keys allowed to log in as me. `>>` adds; a single `>` would wipe the file.
- `chmod 600 ~/.ssh/authorized_keys` lets only my user read or change that file.

**Why chmod matters:** SSH ignores keys in a folder or file that other users could edit, because someone could slip their own key in. With the wrong permissions it quietly falls back to asking for the password.

### 3. Test it

```powershell
ssh <username>@<server-address>
```

It now asks for the key's passphrase instead of the server password. That's how I know the key is being used.

## What broke and how I fixed it

| Problem | What I saw | Cause | Fix |
| --- | --- | --- | --- |
| Key saved with an odd name | The passphrase ended up as the file name | I typed the passphrase at the first prompt, which asks where to save the file | Pressed Enter at the file prompt and typed the passphrase on the next two |
| Copying the key timed out | The copy command hung and gave up | A network problem: the server's static IP was on the wrong network (see the fix in [project 03](../03-ssh-and-static-ip/#mistake-i-found-later-the-wrong-network)) | Fixed the static IP, then ran the copy again |
| SSH still asked for the password | `cat ~/.ssh/authorized_keys` said "No such file" | The copy had never actually run, so the server had no key and fell back to the password | Ran the copy command again from PowerShell on the laptop, not from inside the SSH session |

**What taught me the most:** where a command runs. The copy command has to start on the laptop, because that's where the key file is. Run from inside the SSH session, it's looking for a key on the server that isn't there.

## Result

I log in to the server with my SSH key and its passphrase. The private key stays on my laptop.

## Skills used

- How public and private key pairs work
- Making keys with `ssh-keygen`
- Piping a file into a command on another machine
- Linux file permissions with `chmod` (700 for folders, 600 for private files)
- Telling password login from key login, and checking `authorized_keys`

## What I'd do differently or next

- [x] Turn off password logins on the server ([project 05](../05-turn-off-password-logins/))
- [ ] Swap to my new router and document what breaks
- [x] Set up a media server (Jellyfin instead of Plex, [project 07](../07-docker-and-jellyfin-media-stack/))
- [ ] Fix the server's keyboard layout
