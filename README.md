# Bootsmith — issues and feature requests

**Bootsmith** by InnoVision Games builds SteamOS install media for PCs and handhelds: install SteamOS
(including next to Windows), repair it, and keep device fixes working across SteamOS updates.

This repository holds **bug reports and feature requests only**; Bootsmith's source code is not public.

## Reporting a problem

1. Search the [existing issues](../../issues?q=is%3Aissue) first — someone may already have reported it,
   and a fix or workaround may be listed.
2. Open a [new issue](../../issues/new/choose) and pick the form that fits:
   - **Build failed in the app** — the Windows app (or its build step) stopped with an error.
   - **Problem on the device** — installing, repairing, booting or using SteamOS on your PC or handheld.
   - **Feature request** — something you'd like Bootsmith to do.
3. **Attach the logs** the form asks for. Most problems can't be fixed without them.

### Where the logs are

- **Windows app:** the build log is shown in the app when a build fails — copy it, or use
  *Report a problem* when available.
- **On the USB stick:** the installer and repair tools save their logs in the stick's home folder
  (`/home/deck`): `*-install.log`, `steamos-repair-run.txt`, `steamos-repair.log`.

Logs can include your device model, partition layout and hostname. Look them over before posting,
and remove anything you'd rather not share.

## Questions and chat

For questions, setup help and general discussion, join us on Discord: https://discord.gg/jauXCDGhpR

## Supported devices

Device presets: Acer Predator Atlas 8, OneXPlayer 3. The generic image works on other x86-64 PCs and
handhelds (for example the Lenovo Legion Go, a Steam Machine, or a desktop PC).

Bootsmith is unofficial and not affiliated with Valve. SteamOS and Steam are trademarks of Valve Corporation.
