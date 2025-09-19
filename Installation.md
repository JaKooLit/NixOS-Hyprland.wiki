# Installation

This page summarizes the supported installation paths from the main README, with requirements and notes. If in doubt, use Auto Install.

- Main repo: https://github.com/JaKooLit/NixOS-Hyprland
- README: https://github.com/JaKooLit/NixOS-Hyprland/blob/main/README.md
- Hyprland-Dots (dotfiles pulled during/after install): https://github.com/JaKooLit/Hyprland-Dots

## Requirements

- NixOS 23.11+ (24.11+ recommended)
- UEFI with GPT partitioning
- /boot at least 512MB
- Systemd-boot is default; GRUB requires edits in hosts/default/config.nix and possibly flake.nix
- Disk space: min 64GB (128GB recommended)

> Note: Default packages target the NixOS stable channel; Hyprland may lag upstream. If you select unstable, adjust flake.nix and the host files accordingly before installation.

---

## 1) Auto Install (recommended)

This is the easiest and most robust starting path.

```bash
# Tools (vim optional; use nano if preferred)
nix-shell -p git vim curl pciutils

# One-liner installer
sh <(curl -L https://github.com/JaKooLit/NixOS-Hyprland/raw/main/auto-install.sh)
```

Notes:
- pciutils is used to detect GPU profile (amd | intel | nvidia | nvidia-laptop | vm).
- The installer configures hosts, prompts for key items (timezone defaults to auto-detect), and sets sane defaults.

---

## 2) Manual Install

For those who want hands-on control.

```bash
# Tools
nix-shell -p git vim curl pciutils

# Clone and enter the repo
git clone --depth 1 https://github.com/JaKooLit/NixOS-Hyprland.git ~/NixOS-Hyprland
cd ~/NixOS-Hyprland

# Create a host directory
cp -r hosts/default hosts/<your-hostname>

# Generate hardware config
sudo nixos-generate-config --show-hardware-config > hosts/<your-hostname>/hardware.nix

# Rebuild with flakes (replace <your-hostname>)
NIX_CONFIG="experimental-features = nix-command flakes" \
  sudo nixos-rebuild switch --flake .#<your-hostname>
```

After the base system is up, install the GTK themes and Hyprland-Dots using the links above if desired.

---

## 3) Alternative (install.sh)

Local installer that does not re-download the repo. It is a stripped variant of the auto installer.

```bash
# Minimal tool set
nix-shell -p git curl pciutils

# Clone and enter
git clone --depth 1 https://github.com/JaKooLit/NixOS-Hyprland.git ~/NixOS-Hyprland
cd ~/NixOS-Hyprland

# Run the local installer
./install.sh
```

> Important: Clone into your home directory; some installer paths assume `~/NixOS-Hyprland`.

---

## Post-install tips

- Rebuild: `sudo nixos-rebuild switch --flake .#<host>`
- Update flake inputs: `nix flake update`
- Store maintenance: `nix-store --repair --verify --check-contents && nix-store --optimise`
- Garbage-collect old generations: `sudo nix-collect-garbage -d`
- Theming: Use `nwg-look` to apply GTK theme/icons/cursor (gsettings is unreliable here)
- Keybinds and FAQ (Hyprland-Dots wiki):
  - https://github.com/JaKooLit/Hyprland-Dots/wiki/Keybinds
  - https://github.com/JaKooLit/Hyprland-Dots/wiki/FAQ

## Channel considerations

- Stable channel is recommended for most users.
- If opting for unstable, edit `flake.nix`, `hosts/<host>/packages-fonts.nix`, and `hosts/<host>/config.nix` prior to install.
- Refer to the project CHANGELOG for breaking changes or defaults that were recently changed.