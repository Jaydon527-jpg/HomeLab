# Hardware

| Item | Details |
| --- | --- |
| Make and model | HP Laptop 14-cf0xxx |
| CPU | Intel Core i5-8250U (4 cores / 8 threads, 1.6 GHz base) |
| RAM | 8 GB |
| Storage | 1 TB HDD |
| Network | Wi-Fi, built-in card, on the router's guest network |
| Firmware | UEFI, Secure Boot on |
| Host OS | Ubuntu Server 26.04.1 (replacing Windows 11 Home) |
| Containers | Docker |
| Virtual machines | none yet |

## What runs on it

| Service | Purpose | Project |
| --- | --- | --- |
| OpenSSH server | Remote management from my main laptop, key login only | [03](../projects/03-ssh-and-static-ip/), [04](../projects/04-ssh-keys/), [05](../projects/05-turn-off-password-logins/) |
| Docker | Runs all the apps below in containers | [07](../projects/07-docker-and-jellyfin-media-stack/) |
| Jellyfin | Media server | [07](../projects/07-docker-and-jellyfin-media-stack/) |
| Seerr | Requests for movies and shows | [07](../projects/07-docker-and-jellyfin-media-stack/) |
| Radarr and Sonarr | Manage movies and shows | [07](../projects/07-docker-and-jellyfin-media-stack/) |
| Prowlarr | Manages search sources for Radarr and Sonarr | [07](../projects/07-docker-and-jellyfin-media-stack/) |
| qBittorrent | Download client | [07](../projects/07-docker-and-jellyfin-media-stack/) |

## Notes

- **Lid closed:** the server is set to ignore the lid, so it keeps running when closed ([project 06](../projects/06-keep-running-with-lid-closed/)). It stays plugged in with room for air.
- **Storage:** media lives in `/srv/media` and app settings in `/srv/docker` on the 1 TB drive.
- **Install:** Ubuntu Server replaced Windows 11 Home, using the entire disk ([project 01](../projects/01-ubuntu-server-install/)).

Leave out serial numbers and product keys.
