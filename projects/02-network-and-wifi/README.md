# 02 – Network and Wi-Fi setup

**Status:** Done (server is online over Wi-Fi)  
**Date:** December 2026

## Goal

Get the new Ubuntu server online, install security updates, and move it onto Wi-Fi on a separate network from my family's.

## Why it matters for IT roles

Getting a machine onto the network, reading interface output, and editing network config files are everyday sysadmin and help desk tasks. Keeping lab or test machines on their own network is how IT teams limit the damage when something goes wrong.

## What I used

- Ubuntu Server 26.04.1 on the home lab laptop
- An Ethernet cable for the first connection
- My router's guest Wi-Fi network
- `ip`, `ping`, `apt`, `nano`, `netplan` and `cat`

## Steps

### 1. Get online once by Ethernet

I installed Ubuntu offline, so first I plugged in an Ethernet cable and checked the connection:

```bash
ip a
ping -c 4 ubuntu.com
```

- `ip a` lists the network interfaces and their addresses. `lo` is the loopback (the computer talking to itself), `LOWER_UP` means the cable is physically working, and an `inet` line means the interface has an address.
- `ping -c 4 ubuntu.com` sends 4 test packets to Ubuntu's site. Replies mean the server can reach the internet and look up names.

**Why this matters:** Checking the link, then the address, then the internet, one layer at a time, tells you exactly where a connection breaks.

### 2. Install updates and Wi-Fi support

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install wpasupplicant -y
```

- `apt update` refreshes the list of available packages, and `apt upgrade -y` installs the updates (`-y` answers yes automatically).
- `&&` runs the second command only if the first one worked.
- `wpasupplicant` handles Wi-Fi security and passwords. It wasn't installed because the server was installed offline.

**Why this matters:** Security updates go on first, before a new machine spends much time on a network. And without `wpasupplicant`, the server can't join a password-protected Wi-Fi network at all.

### 3. Choose a separate network for the lab

My router can't do VLANs (virtual networks that split one physical network into separate ones). So I used the router's guest Wi-Fi, which has its own password, as the lab network.

In my words: I didn't want to bring down my family Wi-Fi if something went wrong, and I wanted the lab kept separate for security.

**Trade-off:** my main laptop and any devices that will use Plex have to join the guest network to reach the server.

**Why this matters:** Separating the lab from the home network means a mistake or a security problem on the server stays on the lab side.

### 4. Find the Wi-Fi card's name

```bash
ip -br a
```

`-br` gives a short, one-line-per-interface view. My Wi-Fi card is `wlp2s0`: `wl` means wireless and `p` means it's built in (on the PCI bus). I first misread it as `wlx`, which is the naming pattern for a USB Wi-Fi adapter.

**Why this matters:** Netplan needs the exact interface name. A wrong name means the settings never apply.

### 5. Write the netplan Wi-Fi config

The folder didn't exist after the offline install, so I created it, then the config file:

```bash
sudo mkdir -p /etc/netplan
sudo nano /etc/netplan/60-wifi.yaml
```

The file, with placeholders instead of my real network name and password:

```yaml
network:
  version: 2
  wifis:
    wlp2s0:
      dhcp4: true
      access-points:
        "<WIFI_NAME>":
          password: "<WIFI_PASSWORD>"
```

- `dhcp4: true` means the router hands the server its address automatically.
- `access-points` holds the Wi-Fi network to join and its password.

Then I locked the file down and tested it safely:

```bash
sudo chmod 600 /etc/netplan/60-wifi.yaml
sudo netplan try
```

- `chmod 600` makes the file readable only by the admin, since it holds the Wi-Fi password.
- `netplan try` applies the new settings and rolls them back automatically after 120 seconds unless I confirm. If a mistake cuts off the connection, it fixes itself.

**Why this matters:** `netplan try` is a safety net: a bad network change on a remote server can lock you out, and the automatic rollback prevents that.

## What broke and how I fixed it

The hardest part was syntax errors.

| Problem | What I saw | Cause | Fix |
| --- | --- | --- | --- |
| nano couldn't save the file | `Error writing ... No such file or directory` | The `/etc/netplan` folder didn't exist after the offline install | Created it with `sudo mkdir -p /etc/netplan` |
| Commands didn't run | My commands appeared as text in the file | I typed shell commands inside nano by mistake | Exited nano with Ctrl+X and ran the commands at the `$` prompt |
| Netplan rejected the file | `invalid YAML: aliases are not supported` and indentation errors | Wrong indentation on the interface line, a missing colon after the quoted network name, and a missing space after `password:` | Fixed the spacing and colons, using `sudo cat -A` to see hidden characters |

`cat -A` shows characters you normally can't see: a tab shows as `^I` and each line ends with `$`. YAML needs spaces, not tabs, so this made the problem visible.

**Tip for next time:** use `cat -A`, or read the file back, to catch spacing and colon mistakes before applying it.

## Result

I unplugged the Ethernet cable, and `ping` still works over Wi-Fi. The server is up to date and online on the separate guest network.

## Skills used

- Reading `ip a` and `ip -br a` output (loopback, link state, addresses, interface names)
- Testing connectivity with `ping`
- Updating packages with `apt`
- Writing a netplan YAML config for Wi-Fi
- File permissions with `chmod`
- Safe network changes with `netplan try`
- Troubleshooting YAML with `cat -A`
- Network separation using a guest network

## Next steps (not done yet)

- [x] Give the server an address that doesn't change: the router couldn't reserve one for a guest device, so I set a static IP on the server instead ([project 03](../03-ssh-and-static-ip/))
- [x] Connect over SSH from my main laptop ([project 03](../03-ssh-and-static-ip/))
- [x] Set up SSH keys ([project 04](../04-ssh-keys/))
- [ ] Change the guest Wi-Fi password
- [ ] Swap to my new router and document what breaks (planned on purpose as a learning exercise)
