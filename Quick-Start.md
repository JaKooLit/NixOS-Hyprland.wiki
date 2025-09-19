# Quick Start Cheatsheet

Fastest path and common commands. For details, see Installation and Troubleshooting.

- Installation: ./Installation.md
- Troubleshooting: ./Troubleshooting.md
- README: https://github.com/JaKooLit/NixOS-Hyprland/blob/main/README.md

## Auto Install (recommended)

```bash
nix-shell -p git vim curl pciutils
sh <(curl -L https://github.com/JaKooLit/NixOS-Hyprland/raw/main/auto-install.sh)
```

## Manual (short version)

```bash
git clone --depth 1 https://github.com/JaKooLit/NixOS-Hyprland.git ~/NixOS-Hyprland
cd ~/NixOS-Hyprland
cp -r hosts/default hosts/<host>
sudo nixos-generate-config --show-hardware-config > hosts/<host>/hardware.nix
NIX_CONFIG="experimental-features = nix-command flakes" \
  sudo nixos-rebuild switch --flake .#<host>
```

## Alternative local installer

```bash
nix-shell -p git curl pciutils
git clone --depth 1 https://github.com/JaKooLit/NixOS-Hyprland.git ~/NixOS-Hyprland
cd ~/NixOS-Hyprland
./install.sh
```

## Rebuild and maintenance

```bash
# Rebuild current host from flake dir
sudo nixos-rebuild switch --flake .#<host>

# Update
nix-channel --update
nix flake update

# Store checks and cleanup
nix-store --repair --verify --check-contents
nix-store --optimise
sudo nix-collect-garbage -d
```

## Revert

```bash
# Flake-based config (from old flake dir)
sudo nixos-rebuild switch --flake .#<old-host>

# Non-flake
sudo nixos-rebuild switch
```

## Links

- Keybinds: https://github.com/JaKooLit/Hyprland-Dots/wiki/Keybinds
- FAQ: https://github.com/JaKooLit/Hyprland-Dots/wiki/FAQ
- Discord: https://discord.gg/kool-tech-world