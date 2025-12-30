# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Project Overview

iyaboOS is a live offline OS for cryptocurrencies, inspired by BitKey. It's a NixOS-based bootable ISO image designed to run from DVD/USB without internet connectivity for secure cryptocurrency wallet operations (signing transactions offline).

The project is essentially a specific NixOS configuration that bundles cryptocurrency wallets (Electrum, Electrum-LTC, Monero) and related utilities into a hardened, network-disabled live environment.

## Architecture

### Core Files
- **default.nix**: Main entry point that builds the ISO image. Imports pinned nixpkgs, defines system architecture (default: x86_64-linux), and orchestrates the ISO build process using NixOS modules.
- **configuration.nix**: System configuration defining users, desktop environment (Plasma5/KDE with SDDM), disabled networking, installed packages (cryptocurrency wallets), and security settings.
- **nixpkgs.nix**: Pins a specific nixpkgs version for reproducible builds. Currently pinned to nixos-unstable from January 9, 2021.

### Build Architecture
The build system uses NixOS's ISO image builder (`nixos/modules/installer/cd-dvd/iso-image.nix`) with custom configuration overlays. The ISO generation:
1. Imports all-hardware profile for maximum device compatibility
2. Applies the custom configuration from configuration.nix
3. Generates version ID from git commit hash
4. Creates bootable ISO with EFI and USB support

### Security Design
- Networking is completely disabled (networkmanager, wireless, DHCP all set to false)
- Auto-login enabled for ease of use (appropriate for a live, offline OS)
- Passwordless sudo for wheel group (live OS context)
- Includes GPG agent for encryption/decryption operations
- Supports LUKS-encrypted USB sticks via cryptsetup

### System Configuration
- Desktop: Currently using Plasma5/KDE (previously XFCE, configurable in configuration.nix)
- Display Manager: SDDM (previously LightDM, which had rendering issues)
- Auto-login user: "iyaboOS" with empty password
- Boot: forcepae kernel parameter for old 32-bit computer compatibility

## Common Commands

### Building the ISO Image
```bash
nix-build
```
Output will be in `result/iso/iyaboOS-<version>-<system>.iso`

### Testing in QEMU
```bash
nix-shell -p qemu_kvm
qemu-img create -f qcow2 foo.img 20G
qemu-kvm -m 1024 -drive file=foo.img -drive file=result/iso/<ISO-FILE-NAME>,format=raw,media=cdrom
```

### Flashing to USB
```bash
sudo dd bs=4M if=result/iso/<ISO-FILE-NAME> of=/dev/<USB-DEVICE-ID>
```

### Checking Build Inputs
To see what nixpkgs version is being used:
```bash
cat nixpkgs.nix
```

## Modifying the Build

### Using Different nixpkgs
Edit the `nixpkgs` parameter in default.nix:
- For system nixpkgs: `nixpkgs ? <nixpkgs>`
- For local checkout: `nixpkgs ? "/path/to/nixpkgs"`

### Building 32-bit ISO
Change `system` parameter in default.nix to `i686-linux`

### Adding Packages
Edit the `environment.systemPackages` list in configuration.nix. All packages must be available in the pinned nixpkgs version.

### Switching Desktop Environment
Uncomment/comment the appropriate `desktopManager` options in configuration.nix. Options include:
- `plasma5` (current, KDE Plasma)
- `xfce`
- `lxqt`

## Development Notes

### NixOS-Specific Considerations
- All configuration is declarative via Nix expressions
- Changes require rebuilding the entire ISO (no incremental updates)
- Package availability depends on the pinned nixpkgs version
- The git commit hash is embedded in the ISO version string

### Version Management
Version format: `0.2.git.<7-char-commit-hash>`
The version is automatically extracted from the git repository and embedded in:
- ISO filename
- `/etc/os-release` inside the ISO

### When Making Changes
After modifying configuration files, always test the built ISO in QEMU before flashing to physical media. Pay special attention to:
- Display manager compatibility (SDDM was chosen over LightDM due to rendering issues)
- Hardware support on target devices
- Boot parameters for older hardware (forcepae)
