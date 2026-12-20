# 09 – Pi-hole DNS server

**Status:** In progress (only my main laptop uses it so far)  
**Date:** December 2026

## Goal

Run my own DNS server with Pi-hole, so I can see every name lookup on my network live and block ads and trackers.

## Why it matters for IT roles

DNS is behind a huge share of "the internet is down" tickets. Running a DNS server, freeing a port that's already taken, and tracing where lookups actually go are core networking and support skills.

## What I used

- Ubuntu Server 26.04.1 with Docker ([project 07](../07-docker-and-jellyfin-media-stack/))
- Pi-hole in a Docker container
- My Windows laptop (Wi-Fi DNS settings, `nslookup`, `ipconfig`) and Firefox

## Why Pi-hole

I asked: "I want to learn networking through homelabbing, what project should I start with?" Pi-hole was my first networking project because it shows every DNS lookup as it happens.

**What DNS is:** computers find each other by IP address, but people use names like google.com. DNS turns the name into the address. Every website, app and update starts with a DNS lookup.

**What Pi-hole does** (I asked "so what is Pi-hole doing? Explain like I'm 5"): it's the phone book my laptop asks for addresses. For normal sites it looks up the answer and passes it back. For names on its block lists (ad and tracker servers) it gives back nothing, so the ad never loads. And it keeps a list of every question asked, which is how I can see what my devices are doing.

## Setup steps

### 1. Free up port 53

DNS uses port 53, and Pi-hole needs it. In my words: "Port 53 is not free." I checked what was using it:

```bash
sudo ss -tulpn | grep ':53 '
```

- `ss` lists network connections and listening ports.
- `-t` TCP, `-u` UDP, `-l` only listening ports, `-p` show which program, `-n` show numbers instead of names.
- `grep ':53 '` keeps only port 53.

It showed `systemd-resolved`, Ubuntu's built-in DNS helper, which listens on port 53 for the server itself.

I turned its listener off with a settings file of my own:

```bash
sudo mkdir -p /etc/systemd/resolved.conf.d
sudo nano /etc/systemd/resolved.conf.d/pihole.conf
```

```ini
[Resolve]
DNSStubListener=no
```

`DNSStubListener=no` stops systemd-resolved listening on port 53 but keeps the rest of it running. It's in its own file so an Ubuntu update can't overwrite it (same idea as projects 05 and 06).

The server still needs to look up names for itself, so I pointed its DNS settings file at the real list of DNS servers:

```bash
sudo ln -sf /run/systemd/resolve/resolv.conf /etc/resolv.conf
sudo systemctl restart systemd-resolved
```

- `ln -sf` makes a shortcut (a symbolic link), replacing the old one. `/etc/resolv.conf` is where programs look for DNS servers. It used to point at the port 53 listener I just turned off, so now it points at the file with the actual DNS servers.
- Restarting systemd-resolved applies the change.

Check: `sudo ss -tulpn | grep ':53 '` printed nothing (port 53 free), and `ping google.com` still worked (the server can still look up names).

### 2. Run Pi-hole in Docker

`/srv/docker/pihole/docker-compose.yml`:

```yaml
services:
  pihole:
    image: pihole/pihole:latest
    container_name: pihole
    ports:
      - "53:53/tcp"
      - "53:53/udp"
      - "8081:80/tcp"
    environment:
      TZ: America/Toronto
      FTLCONF_dns_listeningMode: all
    volumes:
      - ./etc-pihole:/etc/pihole
    restart: unless-stopped
```

- **Port 53 on UDP and TCP:** most DNS lookups use UDP, which is fast with no setup. TCP is used when an answer is too big for one UDP packet, so both are open.
- **`8081:80`:** the web dashboard runs on port 80 inside the container, and I show it on 8081 because qBittorrent already uses 8080.
- **`TZ`:** sets the time zone, so the log shows my local time.
- **`FTLCONF_dns_listeningMode: all`:** lets Pi-hole answer devices on the Wi-Fi. By default it only answers devices it sees as local, and traffic coming through Docker can look like it's from somewhere else.
- **`./etc-pihole:/etc/pihole`:** keeps settings and block lists in a folder on the server, so they survive the container being recreated.
- **`restart: unless-stopped`:** comes back after a reboot.

```bash
cd /srv/docker/pihole
sudo docker compose up -d
```

### 3. Set the dashboard password

```bash
sudo docker exec -it pihole pihole setpassword
```

- `docker exec -it pihole` runs a command inside the running container, with a prompt I can type into.
- `pihole setpassword` asks for the new password.

**Why not in the compose file:** a password in the compose file sits there in plain text for anyone who can read it. Setting it this way keeps it out of my files and out of this repo.

### 4. Open the dashboard and test it

The dashboard is at `http://<server-ip>:8081/admin`.

From PowerShell on my laptop, I asked Pi-hole directly:

```powershell
nslookup google.com <server-ip>
```

`nslookup` asks a DNS server for an address, and naming the server IP makes it ask Pi-hole instead of my normal DNS. The answer came back from `<server-ip>#53`, so Pi-hole answered on port 53.

### 5. Point my laptop at Pi-hole

In Windows, in the guest Wi-Fi's settings, I changed DNS from Automatic to **Manual**:

- **Preferred IPv4 DNS:** the server's IP.
- **Alternate DNS:** left blank. If there's an alternate, Windows may use it and skip Pi-hole.

This only applies to the guest Wi-Fi, so other networks aren't affected. To undo it, set DNS back to **Automatic (DHCP)**. The trade-off: if the server is off, websites won't load on the laptop until I switch back.

Then I cleared the laptop's saved DNS answers so it would ask Pi-hole fresh, in a terminal run as administrator:

```powershell
ipconfig /flushdns
```

## What broke and how I fixed it

| Problem | What I saw | Cause | Fix |
| --- | --- | --- | --- |
| Pi-hole couldn't use port 53 | Port 53 not free | systemd-resolved was already listening on it | Turned off its listener with `DNSStubListener=no` and relinked `/etc/resolv.conf` |
| `ipconfig /flushdns` failed | `command not found` | I typed it in my SSH session, so it ran on the Linux server, not Windows | Ran it in an admin terminal on the laptop. Lesson: check the prompt to see which machine you're on |
| Query log showed almost nothing | Only `private.canadianshield.cira.ca` | Firefox uses DNS over HTTPS (to CIRA Canadian Shield, by default in Canada), so it skipped Pi-hole | Turned off DNS over HTTPS in Firefox. Lookups then appeared, like `incoming.telemetry.mozilla.org` (Firefox's background telemetry) |

**What taught me the most:** a device can quietly go around your DNS. My laptop was set to use Pi-hole, but Firefox sent its lookups somewhere else in encrypted form. The query log made that visible.

**Trade-off of turning off DNS over HTTPS:** it encrypted my lookups so my internet provider couldn't see them. Pi-hole's own lookups to the internet aren't encrypted by default, so encrypting those is on my next steps list.

## Ad blocking

- Pi-hole's default block list is on.
- More lists can be added under **Lists**, then loaded with **Tools > Update Gravity** (Gravity is Pi-hole's combined block list).
- **Limit:** DNS blocking works by name, so it can't block ads that come from the same name as the content, like YouTube ads. That needs a blocker in the browser.

## Result

Pi-hole runs in Docker on my server and answers DNS for my main laptop. I can see each lookup live in the query log, and names on the block list are blocked.

## Skills used

- How DNS works: names, addresses, port 53, UDP and TCP
- Finding which program holds a port with `ss`
- Changing systemd-resolved with a drop-in file and fixing `/etc/resolv.conf`
- Running Pi-hole in Docker and keeping a password out of config files
- Testing DNS with `nslookup` and clearing the cache with `ipconfig /flushdns`
- Finding traffic that skipped my DNS (DNS over HTTPS) from the query log

## What I'd do differently or next

- [ ] Point my phone and other devices at Pi-hole
- [ ] Add local names, like `jellyfin.home`, so I don't have to remember addresses and ports
- [ ] Maybe set up encrypted lookups from Pi-hole to the internet
