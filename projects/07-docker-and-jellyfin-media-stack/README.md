# 07 – Docker and a Jellyfin media stack

**Status:** Done  
**Date:** December 2026

## Goal

Run a media server on my lab with Docker: Jellyfin to watch things, plus apps that find, download and sort media into the library automatically.

**Legal use only:** I use this stack only with media I own and public domain films.

## Why it matters for IT roles

Most companies now run software in containers. Installing Docker, running several services from one Compose file, and connecting them over a container network are the same skills used to deploy and support real applications.

## What I used

- Ubuntu Server 26.04.1 on the lab laptop, managed over SSH
- Docker Engine and Docker Compose, installed from Docker's official docs
- Jellyfin, qBittorrent, Prowlarr, Sonarr, Radarr and Seerr, all in containers
- JellySkin theme for Jellyfin

## Why Jellyfin instead of Plex

In my words: "Jellyfin seemed more commonly used, and for remote access with Plex you have to pay." I wanted the media server "for when I want to watch things."

Jellyfin is free and open source, with no account or paid plan needed.

## What each app does

| App | Port | Job |
| --- | --- | --- |
| Jellyfin | 8096 | The media server I watch from |
| Seerr | 5055 | Where I request a movie or show |
| Radarr | 7878 | Manages movies: searches, sends downloads, files them into the library |
| Sonarr | 8989 | Same as Radarr, for shows |
| Prowlarr | 9696 | Manages search sources (indexers) in one place and shares them with Radarr and Sonarr |
| qBittorrent | 8080 | The download client |

How a request flows: I request something in **Seerr** → it goes to **Radarr** (movies) or **Sonarr** (shows) → they search using the sources **Prowlarr** gave them → they send the download to **qBittorrent** → when it's done, Radarr or Sonarr files it into the library → **Jellyfin** shows it.

## Setup steps

### 1. Install Docker

I followed Docker's official install steps for Ubuntu, then tested it:

```bash
sudo docker run hello-world
```

This downloads a tiny test image and runs it. If it prints "Hello from Docker!", Docker can download images and run containers.

**Why Docker:** each app runs in its own container with everything it needs, so apps don't clash with each other or with the server. Updating or removing an app doesn't touch the rest of the system.

### 2. Set up the folders

```text
/srv/docker/media-stack/docker-compose.yml   the one file that defines the whole stack
/srv/docker/<app>/                            each app's settings
/srv/media/downloads/                         where downloads land
/srv/media/movies/                            movie library
/srv/media/shows/                             TV library
```

- **Settings outside the containers (`/srv/docker/<app>`):** a container can be deleted and recreated, for example to update it. Because each app's settings live in a folder on the server, they survive that.
- **All media under one folder (`/srv/media`):** see step 4.

### 3. One Compose file for the whole stack

All six apps are defined in one `docker-compose.yml`. Shortened example of the pattern for one app (placeholders, not my exact file):

```yaml
services:
  radarr:
    image: <radarr image>
    container_name: radarr
    environment:
      - PUID=1000
      - PGID=1000
    volumes:
      - /srv/docker/radarr:/config
      - /srv/media:/media
    ports:
      - 7878:7878
    restart: unless-stopped

  jellyfin:
    image: <jellyfin image>
    container_name: jellyfin
    environment:
      - PUID=1000
      - PGID=1000
    volumes:
      - /srv/docker/jellyfin:/config
      - /srv/media:/media:ro
    ports:
      - 8096:8096
    restart: unless-stopped
```

- **One file:** the whole stack starts with one command, and the file is a record of exactly how it's set up, so I could rebuild it on another machine.
- `container_name` gives each container a fixed name (used in step 5).
- `PUID=1000` and `PGID=1000` make the app run as my normal user instead of root. Files it creates belong to me, and an app that's broken into doesn't have admin rights.
- `volumes` connects a folder on the server (left) to a folder inside the container (right).
- `ports` makes the app's web page reachable from my laptop.
- `restart: unless-stopped` starts the app again after a crash or reboot, unless I stopped it on purpose. Together with [project 06](../06-keep-running-with-lid-closed/), the server runs without me watching it.

Start everything from the stack folder:

```bash
cd /srv/docker/media-stack
sudo docker compose up -d
```

`up` creates and starts the containers, and `-d` runs them in the background so I can close SSH.

### 4. Media folder: one mount, hardlinks, read-only for Jellyfin

Every app sees the same `/srv/media` folder as `/media`.

- **Why one mount:** because downloads and the library are on the same mount, Radarr and Sonarr can use **hardlinks** instead of copying. A hardlink is a second name for the same file on disk, so "moving" a finished download into the library is instant and uses no extra space.
- **Jellyfin gets it read-only (`:ro`):** Jellyfin only needs to play files. Read-only means it can't delete or change my media, by mistake or if it's ever compromised.

### 5. Connect the apps by container name

Inside Docker, the apps share a network and find each other by container name, for example `http://jellyfin:8096` or `radarr:7878`.

**Why names instead of addresses:** a container's internal address can change when it's recreated. The name stays the same, so the connections don't break.

The connections I set up:

- Prowlarr → Radarr and Sonarr (so they get the search sources)
- Radarr and Sonarr → qBittorrent (to send downloads)
- Seerr → Jellyfin, Radarr and Sonarr (to log in with Jellyfin and pass requests on)

### 6. Test it end to end

I tested the whole chain with **Big Buck Bunny**, a public domain short film from the Internet Archive. It went from request to download to library to playing in Jellyfin.

### 7. Theme

I added the **JellySkin** theme through Jellyfin's Custom CSS setting (in the dashboard's general settings), which changes the look without changing Jellyfin itself.

## What broke and how I fixed it

In my words: "Setup wasn't really hard, I just had to really pay attention to the steps. I realized some things weren't connected."

| Problem | What I saw | Cause | Fix |
| --- | --- | --- | --- |
| Radarr couldn't search | "No indexers" warning in Radarr | Prowlarr had the search sources but hadn't passed them to Radarr | Ran **Sync App Indexers** in Prowlarr |
| Requests went nowhere | Requests in Seerr didn't reach Radarr | No Radarr server was added in Seerr | Added Radarr in Seerr's **Services** settings, using `radarr:7878` |

After both fixes, requests flow all the way through. In my words: "Yes it works now."

**What taught me the most:** each app only does one job, so the stack only works when every link in the chain is connected. When something doesn't happen, follow the request from app to app and find the link that's missing.

## Useful commands

```bash
sudo docker ps                                  # list running containers and their ports
sudo docker compose logs radarr                 # show one app's log when something's wrong
sudo docker compose pull && sudo docker compose up -d   # update the apps
```

## Result

Jellyfin runs on my lab with five supporting apps in Docker. I can request a movie or show and it ends up in my library, ready to watch.

## Skills used

- Installing Docker and running containers
- Docker Compose: services, volumes, ports, environment variables, restart policies
- Container networking by name
- Linux folder layout and permissions (`PUID`/`PGID`, read-only mounts)
- Hardlinks and why one shared mount matters
- Connecting apps with API settings and troubleshooting a multi-app chain

## What I'd do differently or next

- [ ] Set up Tailscale for remote access, instead of opening ports on my router
- [ ] Turn on the firewall and make sure every app has a login
- [ ] Add a dashboard page that links to all the apps
- [ ] Swap to my new router and document what breaks
