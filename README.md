# RASHEED OS Royal Edition

A lightweight Debian-based live Linux system designed for older x86_64 computers, including laptops with 2 GB RAM.

## Current build target

- Architecture: AMD64 (x86_64)
- Base: Debian 13 (Trixie)
- Desktop: XFCE
- Boot image: Hybrid ISO (BIOS/UEFI boot support depends on firmware compatibility)
- Build environment: GitHub Actions

## Build

1. Open the **Actions** tab in this repository.
2. Select **Build RASHEED OS ISO**.
3. Press **Run workflow** on the `main` branch.
4. When the run completes, open it and download the artifact named `rasheed-os-royal-amd64`.

A successful workflow is required before an ISO is considered ready. The ISO has not yet been validated on physical hardware.

## Project status

Initial build configuration. Royal branding, custom wallpaper, welcome center, and additional desktop utilities are planned but are not yet implemented.

## Safety

The build workflow only creates a downloadable ISO artifact. It does not write to USB drives or modify computer firmware or disks.
