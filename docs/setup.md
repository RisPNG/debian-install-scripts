# Set up Debian 13 with GNOME

## Install Debian

Back up anything you want to keep before creating a partition table. The layout below assumes a disk you can erase. Boot from the `debian-live-13.x.x-amd64-gnome.iso` image.

1.  Start the "Live system (amd64)".
2.  Skip the initial tour and connect to a network through `Settings`.
3.  Run the "Install Debian" application.
4.  Follow the Calamares installer prompts:
    *   Language: "American English" (Default)
    *   Location: "Asia", "Kuala Lumpur", with locale "en\_GB.UTF-8"
    *   Keyboard: "English (US)", "Default"
5.  For partitioning, choose "Manual Partitioning":
    *   Create a "New Partition Table" with the "GPT" scheme.
    *   Create a 1024 MiB `fat32` partition for `/boot/efi` and set the `boot` flag.
    *   Create a `btrfs` partition using the remaining space for the root directory (`/`).
    *   If you have any additional disks, you can create a `btrfs` partition for the directory (`/ext1`, `/ext2`, ...).
6.  Proceed to set up your user account and complete the installation.
7.  Once you've booted into your new system, it's a good idea to install `timeshift` and create your first "Initial installation" snapshot as a backup.

## Choose the setup options

Review [install.sh](../install.sh) and the [options](../options/) you intend to use. Run the following command from your checkout in a terminal.

```bash
bash install.sh
```

The script can install prerequisites before showing the selection menu. It fetches the options from `main`. Review the selection before confirming it. Some choices change package sources, remove software, or change system settings.

### Other recommended GUI applications that can't be installed with the script

These are best installed manually from their websites.
*   [Vivaldi](https://vivaldi.com/download/)
*   [Stacher](https://stacher.io/)
*   [Insync](https://www.insynchq.com/downloads/linux#debian)
*   [Keyguard](https://github.com/AChep/keyguard-app/releases/latest)
*   [Moonlight](https://github.com/moonlight-stream/moonlight-qt/releases/latest)
*   [Beeper](https://www.beeper.com/download)
*   [Harmonoid](https://harmonoid.com/downloads#)

Reboot one last time, and you should be good to go.

[*Extra*](https://docs.google.com/document/d/14fZTNXHTvwtGg4zEr4JCuajR_uytKWGnToI8DPPUmBQ/edit?usp=sharing)
