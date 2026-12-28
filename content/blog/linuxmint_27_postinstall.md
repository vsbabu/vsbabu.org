+++
title = "LinuxMint 27 - Adrien Cinnamon post install"
date = 2026-12-20T11:00:00+05:30
description = "Things to do after fresh install of Linux Mint 27"
weight = 1
draft = false
in_search_index = true
[taxonomies]
categories = ["snippet"]
tags = [ "linux", "mint", "ubuntu", "snippet"]
+++
Quick snippets and utils that I use to get going once OS install is complete. My laptop is a dual-boot with Windows 11. It already [had Ubuntu 26.04](../ubuntu_26_04_postinstall/) and many of the utils I use are already installed under brew. Since only root was formatted, work needed was simple.
<!-- more -->

## Basics
```sh

# install pending updates
sudo apt update
sudo apt upgrade

sudo apt install   \
  foot foot-themes \ # light weight wayland terminal
  fish tmux        \ # nice shell, multiplexer
  emacs            \ # it is also an editor among a lot many other things
  gimp             \ # image editing
  gimp-data-extras \
  imagemagick      \
  exiftool         \
  qpdf             \ # when you need to trust certs for pdfs
  python3-huggingface-hub

# set fish as my login shell
chsh -s $(which fish)
```

Install additional codecs from `Welcome Screen` app.

Then logout and login; start a new terminal.

```sh
mkdir -p ~/.local/bin
fish_add_path ~/.local/bin
```

I use [Syncthing](https://syncthing.net/downloads/) to sync my folders across other machines in my local network. Since the version in official repos is quite old, download from the site and extract only `syncthing` binary to `~/.local/bin/`.

## Firewall

By default, block all incoming. 

```sh
sudo ufw deny default incoming
sudo ufw allow syncthing 
# the previous didn't work since syncthing template wasn't there. so add manually.
sudo ufw allow 22000/tcp
sudo ufw allow 22000/udp
sudo ufw allow 21027/udp
sudo ufw enable
sudo ufw status verbose
```

## Copy bluetooth devices from Windows 11 partition

```sh
sudo apt install chntpw
cd /tmp
wget https://gist.githubusercontent.com/Mygod/f390aabf53cf1406fc71166a47236ebf/raw/8514b2bd949c1f56a8d922ac284345b489dee871/export-ble-infos.py
# mount Windows partition - check the location and adjust path below
python3 export-ble-infos.py -s /run/media/$USER/Windows/Windows/System32/config/SYSTEM
sudo bash -c 'cp -r ./bluetooth /var/lib && service bluetooth force-reload'
```

## Linux Brew

[Homebrew](https://brew.sh/) has a good collection of software and is usually updated faster. 

```sh
brew doctor
brew install    \
    ripgrep     \ # much better cat
    btop       
```

## Other `.deb` packages

Download the following as `.deb` packages. Mine are all `amd64` versions.

- Browsers:  [Vivaldi](https://vivaldi.com/download/) and [Helium](https://github.com/imputnet/helium-linux/releases).
    -  [Zen](https://zen-browser.app/) is my default and locally installed.
- [Github Desktop](https://github.com/shiftkey/desktop/releases)
- [Password Safe](https://github.com/pwsafe/pwsafe/releases?q=non-windows&expanded=true) for managing passwords

```sh
sudo dpkg -i downloaded_file.deb
# install missing dependencies 
sudo apt -f install
```
## Fix GRUB boot menu

Edit `/etc/defaults/grub` to have following lines. This will automatically boot in last selected boot option in 3 seconds.

```sh
GRUB_DEFAULT=saved
GRUB_SAVEDEFAULT=true
GRUB_TIMEOUT_STYLE=hidden
GRUB_TIMEOUT=3
```

Once edited and saved, run the folling to take effect.

```sh
sudo update-grub

# these below will clean out cached old packages
sudo apt autoclean 
sudo apt autoremove
```

## Enable clam shell mode

I keep laptop closed when working with an external monitor. So, when lid is closed, it is undesirable for laptop power management to take it to standby. Fix this by:

```sh
sudo nano /etc/systemd/login.conf
# uncomment HandleLidSwitch line and change the value to ignore
# HandleLidSwitch=ignore
```

A reboot is needed here to take care of all changes.

## Wayland Tiling WM - Sway

Instead of `i3`, I installed [Sway](https://www.swaywm.org/) for auto-tiling and distraction free environment when that is needed.  Looks nice and superfast. Now it has a good setup gui also [Sway Things](https://sway-things.org/) - install it after adding to software sources as mentioned in their site.

```sh
sudo apt install 
   sway sway-backgrounds  swayidle swaylock  \   # main packages
   fuzzel                                    \   # Super+space launcher
   wlr-randr xdg-desktop-portal-wlr          \   # qrandr for wayland
   waybar                                    \   # top bar utility
   playerctl                                 \   # media control for waybar
   libplayerctl-dev gir1.2-playerctl-2.0     \   #  with dependencies
   pavucontrol                               \   # volume control utility
   wl-clipboard cliphist swappy wf-recorder  \   # clipboard, screen record 
   sway-things                               \   # nice setup utility
   autotiling                                \   # sane tiling setup
   grim                                          # screenshot cli
```

Configs are available on Github as follows [sway](https://github.com/vsbabu/configs/tree/master/sway), [foot terminal](https://github.com/vsbabu/configs/tree/master/foot), [fuzzel launcher](https://github.com/vsbabu/configs/tree/master/fuzzel),
[waybar](https://github.com/vsbabu/configs/tree/master/waybar)

To uninstall, just run the same command changing `install` with `purge` followed by `sudo apt autoremove`.

Note: This seems to cause `waybar` to start in Cinnamon too. Disable it by:
```sh
systemctl --user disable --now waybar.service
```

### Unmount/mount on suspend/resume

I've an external thumbdrive that I use to store models and `uv` cache. After suspend, 
some times that drive gets corrupted. To stop this from happening, we can add `systemd`
hooks to automatically unmount the drive before suspend and mount it when you resume
from sleep.

Use `sudo` to create two executable scripts as below.

`/usr/lib/systemd/system-sleep/unmount-usb`

```sh
#!/bin/sh 
UUID="8daf0a8d-****-****-****-****0b2877c1"

if [ "$1" = "pre" ]; then
    sync
    # Find the device path by UUID and unmount if mounted
    DEV=$(blkid -U "$UUID")
    if [ -n "$DEV" ] && findmnt -n "$DEV" >/dev/null; then
        umount -l "$DEV" || udisksctl unmount -b "$DEV"
    fi
fi

#~ this below is to unmount ALL mounted USBs. I prefer specific once
#~ to be unmount
#if [ "$1" = "pre" ]; then
#    sync
#    # Loop through all USB-connected block partitions and unmount them
#    for dev in $(lsblk -rpno NAME,TRAN,TYPE | awk '$2=="usb" && $3=="part" {print $1}'); do
#        if findmnt -n "$dev" >/dev/null; then
#            umount "$dev"
#        fi
#    done
#fi

```

`/usr/lib/systemd/system-sleep/mount-usb-on-resume`
```sh
#!/bin/bash

UUID="8daf0a8d-****-****-****-****0b2877c1"
MOUNT_POINT="/run/media/****/dotcache"

case "$1" in
    post)
        # Wait briefly for the USB bus and block device to re-initialize
        for i in {1..10}; do
            if [ -e "/dev/disk/by-uuid/$UUID" ]; then
                mkdir -p "$MOUNT_POINT"
                if ! mountpoint -q "$MOUNT_POINT"; then
                    mount -U "$UUID" "$MOUNT_POINT"
                fi
                break
            fi
            sleep 1
        done
        ;;
esac
```
