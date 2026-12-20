# Network

Use placeholder addresses (192.168.X.X) and names here. Never put your real public IP, Wi-Fi name or passwords in this repo.

## Overview

The lab server connects to my router's guest Wi-Fi, which keeps it on a separate network from my family's devices. My router can't do VLANs, so the guest network is how I keep the lab separate. My main laptop joins the guest Wi-Fi to reach the server over SSH (key login only) and to open the apps' web pages. No ports are opened on the router, so nothing on the server is reachable from the internet. Details are in [project 02](../projects/02-network-and-wifi/), [project 03](../projects/03-ssh-and-static-ip/) and [project 07](../projects/07-docker-and-jellyfin-media-stack/).

## Address plan

| Device or VM | IP (placeholder) | Role |
| --- | --- | --- |
| Router | 192.168.X.1 | Gateway |
| Lab server | 192.168.X.50 (static, on the guest network) | Ubuntu Server, SSH, Docker |

## Services and ports

All reachable only from the guest Wi-Fi, at `http://192.168.X.50:<port>` (placeholder address).

| Service | Port |
| --- | --- |
| SSH | 22 |
| Jellyfin | 8096 |
| Seerr | 5055 |
| Radarr | 7878 |
| Sonarr | 8989 |
| Prowlarr | 9696 |
| qBittorrent | 8080 |
| Pi-hole DNS | 53 (UDP and TCP) |
| Pi-hole dashboard | 8081 |

Inside Docker the apps reach each other by container name (for example `radarr:7878`), not by address.

My main laptop uses Pi-hole on the server as its DNS server on the guest Wi-Fi ([project 09](../projects/09-pi-hole-dns/)). Other devices still use their normal DNS.

Not set up yet: Tailscale for remote access, a firewall (ufw), and checking every app has a login.

## Diagram

```text
Internet
   │
Home router (no ports opened)
   ├── Main Wi-Fi ──── family devices
   └── Guest Wi-Fi
         ├── lab server, static IP 192.168.X.50
         │     └── Docker: Jellyfin, Seerr, Radarr, Sonarr, Prowlarr, qBittorrent
         └── my main laptop (SSH with a key, apps' web pages)
```

## Network setup and router change checklist

Passwords, Wi-Fi names and real IP addresses are left out on purpose. This repo is public, and those details would help someone get into my network. I keep the real values on the server and in a private note.

### How the server is connected

| Setting | Value |
| --- | --- |
| Connection type | Wi-Fi (router's guest network) |
| How it gets its address | Static IP set on the server in netplan (the router doesn't allow reservations for guest devices) |
| Server address | 192.168.X.50/24 (placeholder): in the guest network's range, with a high last number outside the addresses the router hands out |
| Gateway | 192.168.X.1 (placeholder): the guest network's gateway, from `ip route` |
| DNS servers | 1.1.1.1 and 8.8.8.8 |
| Network config file | `/etc/netplan/60-wifi.yaml` |

- **Connection type:** ethernet is faster and more stable for a server; Wi-Fi works but drops more often.
- **Static IP:** the server always uses the same address, so SSH and Plex can always find it. The guest Wi-Fi uses a different address range from my main network, so the static IP must use the guest network's numbers. I read them on the server with `ip -br a` (address and `/24`) and `ip route` (gateway). My first try used the main network's numbers and the server lost its connection ([the fix is in project 03](../projects/03-ssh-and-static-ip/#mistake-i-found-later-the-wrong-network)). The router doesn't know the address is taken, so in rare cases it could give it to another guest device. A reservation on a router that allows it would avoid this.
- **Netplan:** Ubuntu Server reads its network settings from `/etc/netplan/`, so this is where Wi-Fi details live.

The netplan file looks like this (placeholders only):

```yaml
network:
  version: 2
  wifis:
    wlp2s0:                    # Wi-Fi card name, from: ip -br a
      dhcp4: false
      addresses:
        - 192.168.X.50/24
      routes:
        - to: default
          via: 192.168.X.1
      nameservers:
        addresses:
          - 1.1.1.1
          - 8.8.8.8
      access-points:
        "<WIFI_NAME>":
          password: "<WIFI_PASSWORD>"
```

After editing it, apply the change at the server's own keyboard (so a mistake can't lock me out of SSH):

```bash
sudo netplan try
```

`netplan try` rolls the change back after 120 seconds unless I confirm it.

### If I replace or reset the router

- [ ] **Update the Wi-Fi name and password in netplan, then run `sudo netplan try`.** The server can't join a network it doesn't know.
- [ ] **Check the static IP still fits the new router's network.** If the new router uses a different address range or gateway, update `addresses` and `via` in netplan, or the server won't be able to reach anything.
- [ ] **Check the server's address with `ip a`.** Confirms it's on the network and has the address I expect.
- [ ] **Connect over SSH from my main laptop.** Proves I can still manage the server remotely.
- [ ] **Open Jellyfin and play something.** Confirms the main service works for the devices that use it.

A software update on the same router usually needs none of this: the server reconnects by itself after the restart and keeps its static address.
