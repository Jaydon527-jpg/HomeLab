# HomeLab

Documenting my IT journey through homelabbing.

I'm a finance coordinator with an accounting diploma, working day to day in QuickBooks and payment systems. I'm working toward a finance systems or ERP analyst role, and this lab is where I'm building the technical side: Linux, networking and security basics.

## Goals

- Run and manage an Ubuntu server from the command line over SSH
- Understand IP addresses, DHCP and subnets on my home network
- Verify downloads, keep the server updated and back it up

## Lab at a glance

| Item | Details |
| --- | --- |
| Hardware | HP Laptop 14-cf0xxx |
| CPU | Intel Core i5-8250U (4 cores / 8 threads, 1.6 GHz base) |
| RAM | 8 GB |
| Storage | 1 TB HDD, plus a 501 GB USB drive for media |
| Firmware | UEFI, Secure Boot on |
| Host OS | Ubuntu Server 26.04.1 (replacing Windows 11 Home) |
| Containers | Docker, running the media stack ([project 07](projects/07-docker-and-jellyfin-media-stack/)) |
| Virtual machines | none yet |

Full details: [docs/hardware.md](docs/hardware.md)

## Network diagram

```text
Internet
   │
Home router
   ├── Main Wi-Fi ──── family devices
   └── Guest Wi-Fi ─── lab server (static IP 192.168.X.50)
                   └── my main laptop (SSH, web pages of the apps)
```

The lab server sits on my router's guest Wi-Fi, so it's kept apart from my family's devices. It has a static IP on the guest network, I manage it over SSH with a key from my main laptop, and nothing is opened to the internet. More in [docs/network.md](docs/network.md).

## Projects

Each project has its own folder in [projects/](projects/). New projects start from the [project template](projects/_template/README.md).

| # | Project | What it shows | Status |
| --- | --- | --- | --- |
| 01 | [Ubuntu Server install](projects/01-ubuntu-server-install/) | Verifying downloads, bootable USB, Linux install, disk troubleshooting | Done |
| 02 | [Network and Wi-Fi setup](projects/02-network-and-wifi/) | Linux networking, netplan, YAML troubleshooting, network separation | Done |
| 03 | [SSH and a static IP](projects/03-ssh-and-static-ip/) | SSH, DHCP, static IP with netplan, connection troubleshooting | Done |
| 04 | [SSH keys](projects/04-ssh-keys/) | SSH key pairs, Linux file permissions, troubleshooting key login | Done |
| 05 | [Turning off SSH password logins](projects/05-turn-off-password-logins/) | Server hardening, SSH config, restarting services, security testing | Done |
| 06 | [Keeping the server running with the lid closed](projects/06-keep-running-with-lid-closed/) | systemd-logind, drop-in config files, remote reboot | Done |
| 07 | [Docker and a Jellyfin media stack](projects/07-docker-and-jellyfin-media-stack/) | Docker, Docker Compose, container networking, connecting multi-app services | Done |
| 08 | [Adding an external drive for media](projects/08-external-media-drive/) | Disks and partitions, formatting, rsync, mounting at boot with fstab | Done |
| 09 | [Pi-hole DNS server](projects/09-pi-hole-dns/) | DNS, freeing a port, Docker, tracing where lookups go | In progress |

## Skills demonstrated

- **Operating systems:** Linux (Ubuntu Server, command line only), Windows (PowerShell)
- **Networking:** IP addressing and subnets (`/24`), DHCP, static IPs, gateways, DNS, Wi-Fi with netplan, network separation with a guest network, finding an IP conflict
- **Security:** checking file hashes and signatures, SSH keys, turning off password logins, read-only mounts, running apps as a normal user instead of root
- **Tools:** Git and GitHub, SSH, Docker and Docker Compose, netplan, systemd, balenaEtcher
- **Command line:** Bash and PowerShell commands, piping between commands, editing config files with nano, file permissions with `chmod`
- **Troubleshooting:** reading error messages, checking a service's real settings, testing a connection step by step (address, `ping`, port, login), following a request through connected apps

## What I'm learning next

- Swapping to my new router and documenting what breaks and how I fix it
- Setting up Tailscale for safe remote access to my media server
- Locking down the server with a firewall and app logins
- Adding a dashboard page that links to all my apps

## Repo layout

```text
HomeLab/
├── README.md            # This page
├── .gitignore           # Keeps secrets and junk files out of GitHub
├── docs/
│   ├── hardware.md      # Laptop specs, OS, storage
│   ├── network.md       # Network overview (placeholder IPs only)
│   ├── learning-log.md  # Dated notes on what I learned
│   └── images/          # Diagrams and pictures
├── projects/
│   ├── _template/       # Copy this folder to start a new project
│   ├── 01-ubuntu-server-install/
│   ├── ...
│   └── 09-pi-hole-dns/
└── scripts/             # Scripts reused across projects
```
