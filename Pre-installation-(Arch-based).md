# Arch

Enable 32 bit packages (if you haven't already):

Uncomment these lines in `/etc/pacman.conf`:

```
[multilib]
Include = /etc/pacman.d/mirrorlist
```

Then sync your package database:

```
sudo pacman -Sy
```

-------------------------

# SteamCMD

SteamCMD is a dependancy of my packages, so if you want to install with the package you will have to install it from the AUR.

-------------------------

# Install packages for manual installation

```
sudo pacman -Sy bash coreutils sudo grep sed awk curl rsync wget findutils tmux jq zip unzip p7zip postfix s-nail
```

-------------------------
