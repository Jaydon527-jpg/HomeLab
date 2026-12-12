# Network

Use placeholder addresses (192.168.X.X) and names here. Never put your real public IP, Wi-Fi name or passwords in this repo.

## Overview

[How the lab connects to your home network: router, switch, Wi-Fi or cable.]

## Address plan

| Device or VM | IP (placeholder) | Role |
| --- | --- | --- |
| Router | 192.168.X.1 | Gateway |
| [Lab laptop] | 192.168.X.X | [Host] |

## Diagram

![Network diagram](images/network-diagram.png)

## Network setup and router change checklist

Passwords, Wi-Fi names and real IP addresses are left out on purpose. This repo is public, and those details would help someone get into my network. I keep the real values on the server and in a private note.

### How the server is connected

| Setting | Value |
| --- | --- |
| Connection type | [Wi-Fi or ethernet] |
| How it gets its address | DHCP reservation on the router |
| Reserved address | 192.168.X.X (placeholder) |
| Network config file | `/etc/netplan/[file-name].yaml` |
| Router make and model | [Router make and model] |

- **Connection type:** ethernet is faster and more stable for a server; Wi-Fi works but drops more often.
- **DHCP reservation:** the router always hands the server the same address, so SSH and Plex can always find it.
- **Netplan:** Ubuntu Server reads its network settings from `/etc/netplan/`, so this is where Wi-Fi details live.

For Wi-Fi, the netplan file looks like this (placeholders only):

```yaml
network:
  version: 2
  wifis:
    wlan0:                     # your Wi-Fi adapter name, from: ip link
      dhcp4: true
      access-points:
        "<WIFI_NAME>":
          password: "<WIFI_PASSWORD>"
```

After editing it, apply the change with:

```bash
sudo netplan apply
```

### If I replace or reset the router

- [ ] **Update the Wi-Fi name and password in netplan, then run `sudo netplan apply`.** The server can't join a network it doesn't know. Skip this if it's on ethernet.
- [ ] **Redo the DHCP reservation on the new router.** Reservations don't carry over, so without this the server's address can change.
- [ ] **Check the server's address with `ip a`.** Confirms it's on the network and has the address I expect.
- [ ] **Connect over SSH from my main laptop.** Proves I can still manage the server remotely.
- [ ] **Open Plex and play something.** Confirms the main service works for the devices that use it.

A software update on the same router usually needs none of this: the server reconnects by itself after the restart, and the reservation stays.
