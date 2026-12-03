# Repository guidance

## Configuration boundaries

- The root flake's Linux target is `m1`, **not** the configured hostname `DESKTOP-349210`. It imports `configuration.nix`; Linux Home Manager is the separate `homeConfigurations.lpbigfish` output.
- Linux system `nixpkgs` and `apple-silicon` follow `aurora` (`channel-testing`). Keep that dependency relationship and the `lib.mkBefore` Apple Silicon/Aurora overlay ordering in `modules/asahi.nix`; do not independently upgrade the system package set.
- `home-nixpkgs` supplies standalone Linux Home Manager and nix-darwin. macOS uses `darwinConfigurations.macbook` with Home Manager embedded in `darwin.nix`; it does **not** import `home/home.nix`.
- `nixos_conf/` is Git-ignored and is not imported by the root flake. Its hosts, CI, secrets, and instruction files do not describe this configuration.
- `modules/gnome-extensions.nix` supplies both Home Manager's extension packages and enabled UUIDs. Change that list rather than duplicating it in dconf.
- `modules/nvim/nvf-configuration.nix` is shared: Linux installs the local `vim-conf` overlay's `my-neovim`; Darwin builds it directly and disables the Wayland clipboard provider. Check both consumers when changing it.

## Verification

Run from `/etc/nixos`. There is no root test suite or flake formatter output.

```sh
nixfmt path/to/changed-file.nix
nix flake check --no-build --no-update-lock-file
```

For focused evaluation, use the affected derivation rather than relying on flake checks to cover custom outputs:

```sh
nix eval --raw --no-update-lock-file .#nixosConfigurations.m1.config.system.build.toplevel.drvPath
nix eval --raw --no-update-lock-file .#homeConfigurations.lpbigfish.activationPackage.drvPath
nix eval --raw --no-update-lock-file .#darwinConfigurations.macbook.system.drvPath
```

- Evaluation is not a build or runtime test. Build Linux without activation using `nix build --no-link --no-update-lock-file .#nixosConfigurations.m1.config.system.build.toplevel`; substitute `.#homeConfigurations.lpbigfish.activationPackage` for Home Manager.
- For a Linux Neovim-only build using the actual system package set: `nix build --no-link --no-update-lock-file .#nixosConfigurations.m1.pkgs.my-neovim`.
- Git-backed flakes omit untracked files: newly imported Nix files must be Git-tracked before these checks can see them.

## Applying and updating

Only activate configurations when requested, not as a verification step.

```sh
# Linux: separate operations; system changes take effect after reboot.
sudo nixos-rebuild boot --flake /etc/nixos#m1 --no-update-lock-file
home-manager switch --flake /etc/nixos#lpbigfish --no-update-lock-file

# macOS: includes Home Manager; run on macOS.
sudo darwin-rebuild switch --flake .#macbook
```

- Dependency updates are deliberately scoped: `nix flake update aurora` for the Linux system; `nix flake update home-nixpkgs home-manager nix-darwin` for user packages/macOS. Avoid an unscoped update for unrelated work.
- `hardware-configuration.nix` is generated; put overrides in `configuration.nix` or modules. Preserve the machine-specific board/firmware settings in `modules/asahi.nix` unless the task concerns them.
- `vendorfw/firmware.cpio` is Git LFS-managed firmware. `result-aurora` is a tracked symlink despite the `result-*` ignore rule; do not casually replace or delete either.
