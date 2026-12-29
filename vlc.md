# VLC media player
> Commands for VLC

## Installing
```sh
sudo pacman -Su vlc vlc-plugins-all vlc-plugin-upnp
```

## Debug
```sh
vlc -vvv 2>&1 | grep -iE "error|cannot|http|access|stream"
```

## Multiple network cards and only one with DLNA
```shell
vlc --miface=enp11s0f0

# Setup
cat ~/.config/vlc/vlcrc | grep miface  
miface=eth0
```
