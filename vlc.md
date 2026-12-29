# VLC media player
> Commands for VLC

## Installing
<sub><sup>2026-12-29</sup></sub>
```sh
sudo pacman -Su vlc vlc-plugins-all vlc-plugin-upnp
```

## Debug
<sub><sup>2026-12-29</sup></sub>
```sh
vlc -vvv 2>&1 | grep -iE "error|cannot|http|access|stream"
```

## Multiple network cards and only one with DLNA
<sub><sup>2026-12-29</sup></sub>
```shell
vlc --miface=enp11s0f0

# Setup
cat ~/.config/vlc/vlcrc | grep miface  
miface=eth0
```
