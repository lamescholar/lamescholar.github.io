---
layout: page
title: Linux
---

#### Installation

<https://kskroyal.com/arch-win11-dualboot-2024/>

A great guide how to dual boot Arch Linux alongside Windows.

Alternative:

Linux Mint Debian Edition - <https://www.linuxmint.com/download_lmde.php>
<br><br>

#### Linux basics

On Linux, all action happens in the console. Console has two main text editors: vim and nano.

```
vim 1.txt
nano 1.txt
```

Keys to save and exit

vim:

`:wq`

nano:

`Ctrl+O Enter Ctrl+X`

Keys to copy and paste in the console:<br>
Ctrl+Shift+C, Ctrl+Shift+V

Command to list files:

`ls -l`

Package managers:

```
sudo pacman -S <package>
yay -S <package>
```

<https://github.com/Jguer/yay>

A command to see the memory use:

`fastfetch`

If GNOME didn't start, hit Alt+F2 to open terminal. 
<br><br>

#### Applications

qBittorent (BitTorrent client)

```
sudo pacman -S qbittorrent
sudo pacman -S qt6ct
yay -S adwaita-qt6-git
```
<br>

Nicotine+ (Soulseek client)

`sudo pacman -S nicotine+`
<br><br>

CDEmu (to mount ISO images)

```
sudo pacman -S cdemu-client
sudo modprobe vhba
ls -l /dev/vhba_ctl
```
<br>

mpv (video player)

`sudo pacman -S mpv`

```
mkdir -p ~/.config/mpv/script-opts
echo 'windowcontrols_independent=no' >> ~/.config/mpv/script-opts/osc.conf
```

config file

```
vo=gpu-next
gpu-api=vulkan
profile=high-quality

fullscreen=yes
save-position-on-quit=yes

osd-font="DejaVu Sans"
sub-font="Arial"
sub-font-size=42
sub-color="#cbcbcb"
osd-border-size=2
sub-shadow-offset=1
```

key bindings

```
ALT+=         add video-zoom 0.1
MBTN_LEFT     cycle pause
MBTN_RIGHT    ignore
r             cycle_values video-rotate 90 180 270 0
ctrl+up       add sub-pos -2
ctrl+down     add sub-pos +2
```

useful keys

j - to cycle through subtitles<br>
v - to toggle subtitles<br>
Shift+F, Shift+G - to change the size of subtitles<br>
Alt+=, Alt+-, Alt+Backspace - zoom in, zoom out, reset

mpv-file-browser - <https://github.com/CogentRedTester/mpv-file-browser>
<br><br>

VLC (to play DVDs)

`sudo pacman -S vlc vlc-plugins-all`
<br><br>

Jellyfin (to stream MKVs)

```
sudo pacman -S jellyfin-server jellyfin-web
sudo systemctl enable --now jellyfin.service
sudo systemctl start jellyfin.service
```

<http://localhost:8096/>
<br><br>

Fooyin (music player)

`sudo pacman -S fooyin pipewire-alsa`
<br><br>

XnView (image viewer)

`yay -S xnviewmp`

Settings:

General->Theme->Dark

View->Show scrollbars
<br><br>

Geany (text editor)

`sudo pacman -S geany geany-plugins`
<br><br>

LibreOffice (libre Word)

`sudo pacman -S libreoffice-still`

To paste without formatting: Ctrl+Shift+V
<br><br>

Calibre (EPUB reader)

`sudo pacman -S calibre`

Settings: [EPUB](/en/epub)
<br><br>

zathura (PDF reader)

`sudo pacman -S zathura zathura-pdf-mupdf zathura-djvu`

Settings:

```
mkdir -p ~/.config/zathura
touch ~/.config/zathura/zathurarc
```

```
map <Left> navigate previous
map <Right> navigate next
set selection-clipboard clipboard
set font "monospace 15"
set window-height 2000
set window-width 3000
set scroll-step 80
set zoom-step 10
set guioptions "svh"
```

Tab - Contents<br>
100G - go to page 100<Br>
100= - zoom 100%<br>
<br><br>

Okular (PDF reader)

```
sudo pacman -S okular
cd /usr/share/applications/
sudo rm okularApplication_*.desktop
```
<br>

Normcap (OCR)

```
flatpak install flathub com.github.dynobo.normcap
flatpak run com.github.dynobo.normcap
```
<br>

GoldenDict-ng (dictionary app)

`yay -S goldendict-ng`
<br><br>

Recoll (full-text search)

```
sudo pacman -S recoll
sudo pacman -S aspell-en
```
<br>

dvdbackup (to rip disc into ISO image)

<https://wiki.archlinux.org/title/Dvdbackup>
<br><br>

MakeMKV (to rip disc into MKV files)

Install via Wine.
<br><br>

Handbrake (to transcode MKV)

`sudo pacman -S handbrake`
<br><br>

Subtitle Edit (to translate subtitles)

```
yay -S subtitleedit
```
<br>

Audiobookshelf (Audiobook player)

```
sudo pacman -S docker
sudo systemctl start docker
sudo systemctl enable docker

sudo docker run -d \
  --name audiobookshelf \
  --restart unless-stopped \
  -p 13378:80 \
  -v <path to folder with audiobooks>:/audiobooks \
  -v <path for application files>:/config \
  -v <path for application files>:/metadata \
  -e TZ="America/Toronto" \
  ghcr.io/advplyr/audiobookshelf:latest
```
<br>

Steam

`sudo nano /etc/pacman.conf`

Uncomment:

```
#[multilib]
#Include = /etc/pacman.d/mirrorlist
```

```
sudo pacman -Syu
sudo pacman -S steam
```

AMD: vulkan-radeon
<br><br>

Lutris (to install and play games)

`sudo pacman -S lutris gamescope`
<br><br>

You probably noticed that usually you can install a program by typing:

`yay -S package`

It's that easy. If the package is not found, look up `<program name> arch` to find the right name of AUR package.
<br><br>

#### Issues

External disk:<br>
/etc/fstab<br>
defaults,nofail,x-systemd.device-timeout=5  0   0

Hibernate:<br>
/etc/systemd/logind.conf
<br><br>

#### Fonts

```
# Windows fonts
yay -S ttf-ms-fonts

# Liberation Mono 
sudo pacman -S ttf-liberation

# Bookerly
yay -S amazon-fonts

# Chinese, Japanese, Korean
sudo pacman -S noto-fonts-cjk
```
<br>

[dual-boot.html](/files/dual-boot.html)

<iframe src="{{ '/files/dual-boot.html' | relative_url }}" 
        width="100%" 
        height="500px" 
        style="border: 1px solid #ddd;">
</iframe>
