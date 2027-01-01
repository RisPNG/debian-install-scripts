<h1 align="center">Debian 13 "Trixie" GNOME Post-Installation Setup</h1>
<p align="center">Choose the applications, desktop settings, and system changes you want on a fresh Debian installation.</p>

I use these scripts for my own Debian setup. Start with the [installation guide](docs/setup.md) for a new system. If Debian is already installed, go to [Choose the setup options](docs/setup.md#choose-the-setup-options).

## Before you run anything

Read [install.sh](install.sh) and the [individual options](options/) first. The installer uses `sudo`, can install prerequisites before the menu opens, and fetches options from `main`. Some choices remove applications or change security settings. Back up your data and review the changes before proceeding.

[setup_btrfs_after_partition.sh](setup_btrfs_after_partition.sh) is a separate script for an installation environment with the future root mounted at `/target`. Leave it out of a normal desktop setup.

## License

The [BSD Zero Clause License](LICENSE) covers the original installation scripts. The [third-party notices](THIRD-PARTY-NOTICES) cover bundled GNOME extensions. Themes, profiles, icons, and other third-party material retain their own terms.
