# Learning log

Short, dated notes on what I learned. Newest first.

| Date | What I worked on | What I learned |
| --- | --- | --- |
| 2026-12-20 | [Pi-hole DNS](../projects/09-pi-hole-dns/) | A browser can go around your DNS with DNS over HTTPS, and the query log shows it |
| 2026-12-20 | [External media drive](../projects/08-external-media-drive/) | Check a drive's name, size and format before formatting, and mount by UUID because names can change |
| 2026-12-13 | [Docker and Jellyfin media stack](../projects/07-docker-and-jellyfin-media-stack/) | Apps in a stack only work when every connection is set up, so follow a request from app to app to find the missing link |
| 2026-12-13 | [Lid closed](../projects/06-keep-running-with-lid-closed/) | logind settings in a drop-in file keep the server awake with the lid closed, after a reboot |
| 2026-12-13 | [Password logins off](../projects/05-turn-off-password-logins/) | A service keeps the settings it started with until it's restarted |
| 2026-12-12 | [SSH keys](../projects/04-ssh-keys/) | Where a command runs matters: the key copy has to start on the laptop that holds the key |
| 2026-12-12 | [Static IP fix](../projects/03-ssh-and-static-ip/#mistake-i-found-later-the-wrong-network) | A static IP has to be on the same network as the Wi-Fi it joins, and outside the router's DHCP range |
| 2026-12-12 | [SSH and a static IP](../projects/03-ssh-and-static-ip/) | Every device has its own address, and the user name goes before the `@` |
| 2026-12-12 | [Network and Wi-Fi](../projects/02-network-and-wifi/) | YAML is strict about colons and spaces, and `netplan try` rolls back a bad change |
| 2026-12-12 | [Ubuntu Server install](../projects/01-ubuntu-server-install/) | Verify a download's hash before using it, and read past harmless warnings to find the real error |
