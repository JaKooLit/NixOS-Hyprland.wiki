# Troubleshooting

This page collects common issues and tips. Also see the README and CHANGELOG for recent behavior changes.

- README: https://github.com/JaKooLit/NixOS-Hyprland/blob/main/README.md
- CHANGELOG: https://github.com/JaKooLit/NixOS-Hyprland/blob/main/CHANGELOG.md
- Hyprland-Dots wiki (Keybinds/FAQ):
  - https://github.com/JaKooLit/Hyprland-Dots/wiki/Keybinds
  - https://github.com/JaKooLit/Hyprland-Dots/wiki/FAQ

## GTK theme, icons, or cursor not applied

Symptoms: Applications don’t pick up the theme or cursor.

Fix:
- Launch `nwg-look` and set theme, icons, and cursor.
- Global GTK_THEME and QT_STYLE_OVERRIDE are intentionally not set to allow dynamic previews; this is by design.

## Missing pciutils or GPU detection issues

- Ensure pciutils is present during install: `nix-shell -p pciutils`
- The installer uses GPU profile detection and asks for confirmation; verify the selection matches your hardware (amd | intel | nvidia | nvidia-laptop | vm).

## Dark mode / theming inconsistencies

- Dark defaults are applied via system dconf (prefer-dark, Adwaita-dark, Papirus-Dark, Bibata cursor) in a specific order.
- If apps misbehave, try re-applying theme in `nwg-look`, and restart the affected application.

## Zsh or oh-my-zsh not loading as expected

- The defaults enable programs.zsh system-wide and oh-my-zsh for the primary user.
- Ensure your `~/.zshrc` sources `/etc/zshrc`. The installer ensures this, but custom user changes can override it.

## Reverting to your previous configuration

- With flakes: from your previous flake directory:
  ```bash
  sudo nixos-rebuild switch --flake .#<old-host>
  ```
- Without flakes:
  ```bash
  sudo nixos-rebuild switch
  ```
- Or boot an older generation via your bootloader.
- After reverting or removing profiles, clean old outputs:
  ```bash
  sudo nix-collect-garbage -d
  ```

## Nix maintenance commands

```bash
# Update channels and flakes
nix-channel --update
nix flake update

# Verify and optimize store
nix-store --repair --verify --check-contents
nix-store --optimise

# Remove old generations
sudo nix-collect-garbage -d
```

## Channel selection (stable vs unstable)

- Stable is recommended. If switching to unstable, adjust `flake.nix` and host files before installation.
- Review the CHANGELOG for recent changes (e.g., AGS re-added, pyprland present but disabled by default, package consolidations, driver toggles per host).

## Nvidia 470 series (older GPUs)

- See: https://github.com/JaKooLit/Hyprland-Dots/discussions/123#discussion-6035205

## Helper scripts

- The installer provides helpers like `fupdate`/`frebuild` that target the active host. If they seem off, confirm your active host and paths, and consult recent CHANGELOG entries.

## Still stuck?

- Open an issue: https://github.com/JaKooLit/NixOS-Hyprland/issues
- Join Discord: https://discord.gg/kool-tech-world