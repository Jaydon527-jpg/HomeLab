# 08 – Adding an external drive for media

**Status:** Done  
**Date:** December 2026

## Goal

Move my media onto a separate USB drive, so downloads stop filling up the server's main disk, and have it mount by itself every time the server starts.

## Why it matters for IT roles

Adding storage, formatting it, moving data safely and making it mount at boot are everyday sysadmin jobs. So is the habit this project taught me the hard way: check exactly which disk you're about to wipe.

## What I used

- Ubuntu Server 26.04.1 on the lab laptop, over SSH
- A 501 GB USB drive
- The Docker media stack from [project 07](../07-docker-and-jellyfin-media-stack/)

## Why I needed it

In my words: "I ran out of space very quickly downloading media." A test download (Big Buck Bunny) stopped with a "not enough space" error.

## Setup steps

### 1. Find the drive

I plugged the drive in, but `df -h` (which lists mounted drives and their free space) didn't show it. That's because plugging in a drive on a server doesn't mount it: Linux sees it, but it isn't attached to a folder yet.

To see what Linux noticed, I watched the kernel log live while unplugging and replugging the drive:

```bash
sudo dmesg -w | grep -i -E "usb|sd"
```

- `dmesg` shows the kernel's messages, including new hardware. `-w` keeps watching for new lines.
- `grep -i -E "usb|sd"` shows only lines with "usb" or "sd" in them, ignoring case.

**Why the filter:** the log was flooded with harmless "Correctable" PCIe errors from the laptop's built-in Wi-Fi card. Filtering hid that noise, and the drive showed up as `sdb`, 501 GB, with one partition, `sdb1`.

### 2. Check what's on it

```bash
lsblk -f /dev/sdb
```

`lsblk` lists disks and partitions, and `-f` adds the format and label. In my words: "I had to check if it was formatted as a Windows device." It was exFAT, a Windows-friendly format.

Before wiping it, I looked inside without being able to change anything:

```bash
sudo mkdir -p /mnt/usb
sudo mount -o ro /dev/sdb1 /mnt/usb
```

`-o ro` mounts it read-only, so looking can't damage anything. Nothing important was on it, so I unmounted it with `sudo umount /mnt/usb`.

### 3. Format it as ext4

```bash
sudo mkfs.ext4 -L media /dev/sdb1
```

- `mkfs.ext4` erases the partition and makes a new ext4 file system, the standard Linux format.
- `-L media` gives it the label "media", so it's easy to recognise in `lsblk`.

**Why ext4 instead of exFAT:** exFAT doesn't support Linux file owners and permissions. My Docker apps run as my normal user ([project 07](../07-docker-and-jellyfin-media-stack/)) and need to own their files, so the drive has to support permissions.

### 4. Copy the media across

I stopped the apps first, so nothing was writing files during the copy:

```bash
cd /srv/docker/media-stack
sudo docker compose down
```

Then I mounted the new drive and copied everything:

```bash
sudo mount /dev/sdb1 /mnt/usb
sudo rsync -aH --info=progress2 /srv/media/ /mnt/usb/
```

- `rsync` copies files and can pick up where it left off if interrupted.
- `-a` keeps owners, permissions and dates, so the apps can still use the files.
- `-H` keeps hardlinks as hardlinks, so linked files don't turn into two full copies.
- `--info=progress2` shows overall progress.
- The slash at the end of `/srv/media/` means "copy what's inside this folder", not the folder itself.

Then I kept the old folder as a backup and made an empty one for the drive to mount on:

```bash
sudo mv /srv/media /srv/media-old
sudo mkdir /srv/media
```

### 5. Mount it at /srv/media on every boot

Drives that mount at startup are listed in `/etc/fstab`. I added this line (UUID left out here):

```
UUID=<uuid> /srv/media ext4 defaults,nofail 0 2
```

- `UUID=<uuid>` identifies the drive by its unique ID, from `lsblk -f`. Names like `sdb` can change when a drive is replugged, but the UUID doesn't.
- `/srv/media` is where it mounts. It's the same folder the apps already used, so **the Docker setup didn't need any changes**.
- `ext4` is the format.
- `nofail` lets the server finish starting even if the drive is unplugged. Without it, a missing drive can stop the boot.
- `0 2` means no old-style backup, and check the drive for errors at boot after the main disk.

Then:

```bash
sudo systemctl daemon-reload
sudo mount -a
```

`daemon-reload` makes the system re-read fstab, and `mount -a` mounts everything listed in it that isn't mounted yet. That also tests the line: if it's wrong, you find out now, not at the next reboot.

### 6. Label the system disk too

```bash
sudo e2label /dev/mapper/ubuntu--vg-ubuntu--lv DO-NOT-FORMAT
```

`e2label` sets the label of an ext4 file system. Now `lsblk -f` shows `DO-NOT-FORMAT` on the server's own disk right beside `media` on the USB drive, so I can't mix them up.

The new label only showed in `lsblk` after a reboot, because it reads a list that the system had saved before the change.

### 7. Reboot and check

I rebooted to prove the drive mounts by itself. `df -h` shows `/srv/media` on `sdb1` with about 391 GB free.

## What broke and how I fixed it

| Problem | What I saw | Cause | Fix |
| --- | --- | --- | --- |
| Drive not in `df` | Plugged in, but not listed | A plugged-in drive isn't mounted automatically on a server | Found it in the kernel log with `dmesg -w` and `grep` |
| Couldn't spot the drive in the log | Hundreds of "Correctable" PCIe errors | Harmless messages from the built-in Wi-Fi card | Filtered for "usb" and "sd" while replugging |
| Nearly formatted the wrong disk | The drive vanished from `lsblk`, and `sda1` (vfat) looked like it might be the drive | I unplugged the drive when I was told to detach it, which meant unmount (`umount`). `sda1` was the server's own boot partition | Stopped before formatting, replugged and checked name, size and format |
| `/srv/media` was still on the laptop disk | `df` showed the main disk, not `sdb1` | The fstab line had never been saved in nano | Added the line with `echo '...' \| sudo tee -a /etc/fstab`, then `daemon-reload` and `mount -a` |

`echo '...' | sudo tee -a /etc/fstab` adds a line to the end of a protected file in one go: `tee -a` appends (`-a`) instead of overwriting, and runs with admin rights.

## What taught me the most

In my words: "I almost formatted my drive." The lesson: **drive names**. Always check the name, size and format before formatting anything.

How the names work:

- `sd` means a storage disk.
- The letter is the order Linux found it in. `sda` is usually the system disk, and `sdb` the next one.
- The number is the partition, so `sdb1` is the first partition on `sdb`.
- The letters can change when drives are replugged, which is why fstab uses the UUID and why labels help.

## Result

My media lives on the USB drive at `/srv/media`, with about 391 GB free, and it mounts by itself at startup. The apps use the same `/srv/media` path as before.

## Skills used

- Finding new hardware with `dmesg` and `lsblk`
- Read-only mounts to check a drive safely
- Formatting with `mkfs.ext4` and labelling with `e2label`
- Copying data safely with `rsync`, keeping permissions and hardlinks
- Mounting at boot with `/etc/fstab`, UUIDs and `nofail`
- Testing config changes with `mount -a` before rebooting

## What I'd do differently or next

- [ ] Start the media stack again if needed (`sudo docker compose up -d`) and check the apps are running after the reboot
- [ ] Once Jellyfin looks right, delete the backup folder `/srv/media-old`
