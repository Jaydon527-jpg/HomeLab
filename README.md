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
| Storage | 1 TB HDD |
| Firmware | UEFI, Secure Boot on |
| Host OS | Ubuntu Server 26.04.1 (replacing Windows 11 Home) |
| Virtualization | none yet |

Full details: [docs/hardware.md](docs/hardware.md)

## Network diagram

<!-- Add your diagram at docs/images/network-diagram.png, then remove this comment. -->
![Network diagram](docs/images/network-diagram.png)

[One or two sentences on how the lab connects to your home network. Use placeholder addresses like 192.168.X.X, never your real ones.] More in [docs/network.md](docs/network.md).

## Projects

Each project has its own folder in [projects/](projects/). New projects start from the [project template](projects/_template/README.md).

| # | Project | What it shows | Status |
| --- | --- | --- | --- |
| 01 | [Ubuntu Server install](projects/01-ubuntu-server-install/) | Verifying downloads, bootable USB, Linux install, disk troubleshooting | Installed |
| 02 | [Network and Wi-Fi setup](projects/02-network-and-wifi/) | Linux networking, netplan, YAML troubleshooting, network separation | Done |
| 03 | [SSH and a static IP](projects/03-ssh-and-static-ip/) | SSH, DHCP, static IP with netplan, connection troubleshooting | Done |
| 04 | [SSH keys](projects/04-ssh-keys/) | SSH key pairs, Linux file permissions, troubleshooting key login | Done |
| 05 | [Turning off SSH password logins](projects/05-turn-off-password-logins/) | Server hardening, SSH config, restarting services, security testing | Done |
| 06 | [Keeping the server running with the lid closed](projects/06-keep-running-with-lid-closed/) | systemd-logind, drop-in config files, remote reboot | Done |
| 07 | [Docker and a Jellyfin media stack](projects/07-docker-and-jellyfin-media-stack/) | Docker, Docker Compose, container networking, connecting multi-app services | Done |

## Skills demonstrated

- **Operating systems:** [e.g. Linux (Ubuntu), Windows Server]
- **Networking:** [e.g. IP addressing, DNS, DHCP, firewall rules]
- **Tools:** [e.g. Git, SSH, VirtualBox]
- **Scripting:** [e.g. Bash, PowerShell]
- **Troubleshooting:** [e.g. reading logs, fixing broken services]

## What I'm learning next

- Swapping to my new router and documenting what breaks and how I fix it
- Setting up Tailscale for safe remote access to my media server
- Locking down the server with a firewall and app logins
- [Certification you're working toward]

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
│   └── 01-project-name/
└── scripts/             # Scripts reused across projects
```

## Contact

[LinkedIn link] · [Another way to reach you]
