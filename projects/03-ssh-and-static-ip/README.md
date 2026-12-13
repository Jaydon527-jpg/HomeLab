# 03 – SSH and a static IP

**Status:** Done (SSH works from my main laptop; the server has a fixed address)  
**Date:** December 2026

## Goal

Connect to the server over SSH from my main laptop, and give the server an address that doesn't change.

## Why it matters for IT roles

SSH is how admins manage Linux servers without sitting at them. Giving servers fixed addresses, and figuring out why a connection fails, are core networking and help desk skills.

## What I used

- The Ubuntu server on the guest Wi-Fi network
- My main laptop (Windows), also joined to the guest Wi-Fi
- My router's admin page
- `ip`, `ping`, `ss`, `whoami`, `netplan` on the server; `ipconfig` and `ssh` on the laptop

## Why a fixed address

In my words: my home lab needs a static IP, or everything breaks when the IP address eventually changes because of DHCP.

The server itself keeps running when its address changes. What breaks is everything that connects to it, like SSH now and Plex later, because they're looking for the old address.

## Steps

### 1. Try a DHCP reservation on the router

My plan was to have the router always give the server the same address (a DHCP reservation). The router's DHCP page only showed the router's IP, the subnet mask and the lease time:

- **Router IP:** the router's own address, which is also the gateway devices use to reach the internet.
- **Subnet mask:** which addresses count as the local network.
- **Lease time:** how long a device keeps an address before it has to ask again.

The server's device page showed "IP type: Dynamic", but I couldn't change it, because the server is on the guest network. So the reservation wasn't possible, and I needed another way.

**Why this matters:** Knowing what each DHCP setting means is what let me see that the router wasn't going to work for this, and switch to a different approach.

### 2. Connect over SSH from my main laptop

My laptop has to be on the guest Wi-Fi too, since the lab is a separate network. Then, from the laptop:

```powershell
ssh <username>@<server-address>
```

It didn't work the first time (see the troubleshooting section below). Once both problems were fixed, I could log in to the server from my laptop.

**Why this matters:** With SSH working, I can run the server from my main laptop and it doesn't need a screen or keyboard.

### 3. Give the server a static IP

Since the router couldn't reserve an address, I set a fixed one on the server itself. First I found the gateway (the router's address):

```bash
ip route
```

The line starting `default via` shows the gateway. Then I edited `/etc/netplan/60-wifi.yaml`. With placeholder values, it looks like this:

```yaml
network:
  version: 2
  wifis:
    wlp2s0:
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

- `dhcp4: false` stops the server asking the router for an address.
- `addresses` is the fixed address. It has to be on the same network as the Wi-Fi the server joins (my first try wasn't; see the fix below). `/24` is the subnet mask written short (255.255.255.0).
- `routes` with `to: default` sends all internet traffic through the gateway.
- `nameservers` are public DNS servers (Cloudflare's and Google's) that turn names like ubuntu.com into addresses.
- I wrote the nameservers as a dash list because I couldn't type square brackets on the server. The keyboard layout is probably set wrong, which is on my to-do list.

I applied it at the server's own keyboard, so a mistake couldn't lock me out of SSH:

```bash
sudo netplan try
```

Then I checked it with `ip -br a` (the fixed address shows), `ping` (internet still works) and SSH from my laptop (still connects).

**Why this matters:** Now SSH, and Plex later, can always find the server at the same address.

**Trade-off:** the router doesn't know this address is taken, so in rare cases it could hand the same address to another guest device. Reserving the address on my own router later would avoid that.

## Mistake I found later: the wrong network

The static IP worked at first, then SSH started timing out. In my words: "I think the main issue was I was using my main Wi-Fi IP in my server. I swapped it and then after going through the steps again from the beginning it worked."

How I tracked it down:

1. **SSH timed out, but SSH was running.** `ss -tln | grep :22` showed the server listening on port 22, and `sudo ufw status` showed the firewall was inactive, so neither was blocking me.
2. **Ping still answered with the server turned off.** That meant another device had the same address: an IP conflict.
3. **The server couldn't reach its gateway.** My static address used the main network's numbers, but the server is on the guest Wi-Fi, which uses a different range. A device can only talk directly to addresses on its own network, so it had no way out.

How I fixed it:

1. Switched netplan back to `dhcp4: true` and put `#` in front of the static lines, so they were kept but ignored. SSH worked again.
2. Read the guest network's real numbers from the server itself: `ip -br a` for its address and `/24`, and `ip route` for the gateway (the `default via` line).
3. Set the static IP again on the guest network, with a high last number. I pinged it first to check nothing else answered there.
4. Shrank the DHCP range on my main network so the router stops handing out the top addresses.

**Lesson:** a static IP has to be on the same network as the Wi-Fi it joins, and outside the addresses the router hands out. Check the numbers with `ip -br a` and `ip route` on the server instead of copying them from another device.

## What broke and how I fixed it

| Problem | What I saw | Cause | Fix |
| --- | --- | --- | --- |
| SSH timed out | No response from the server | I was using the wrong address. I'd assumed the router and server shared one, and the server's address had also changed when it moved from Ethernet to Wi-Fi | Checked addresses with `ipconfig` on the laptop and `ip` on the server, tested with `ping`, and confirmed SSH was listening with `ss -tln \| grep :22` |
| SSH password kept failing | Password rejected | I left out the user name, so Windows sent my Windows user name instead | Used `ssh <username>@<server-address>`, finding the right name with `whoami` on the server |

What each check does:

- `ipconfig` (Windows) shows the laptop's own address and its gateway.
- `ping <address>` tests whether a device answers at all.
- `ss -tln | grep :22` lists the ports the server is listening on and filters for port 22, the SSH port. If it shows up, SSH is running and waiting.
- `whoami` prints the user name you're logged in as.

**What taught me the most:** the wrong address. Every device has its own address. The router is usually the one ending in `.1`, and the server's address can change when it moves networks. I also learned that the prompt reads `user@hostname`: the part before the `@` is the user name to log in with, and the part after is the computer's name.

## Result

I can SSH into the server from my main laptop, and the server keeps the same address on the guest Wi-Fi.

## Skills used

- DHCP basics: router IP, subnet mask, lease time, reservations
- SSH from Windows to Linux
- Troubleshooting a connection one step at a time: right address, `ping`, port listening, credentials
- Reading routes with `ip route` and finding the gateway
- Static IP configuration with netplan, including CIDR notation (`/24`) and DNS servers
- Safe network changes with `netplan try`
- Finding an IP conflict and a wrong-subnet address

## Next steps (not done yet)

- [x] Set up SSH keys instead of password login ([project 04](../04-ssh-keys/))
- [x] Turn off password logins ([project 05](../05-turn-off-password-logins/))
- [ ] Fix the server's keyboard layout
- [ ] Change the guest Wi-Fi password
- [ ] Swap to my new router and document what breaks (planned on purpose as a learning exercise)
- [x] Set up a media server (Jellyfin instead of Plex, [project 07](../07-docker-and-jellyfin-media-stack/))
- [ ] Maybe set up Tailscale for access away from home
