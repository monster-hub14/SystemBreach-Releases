# System Breach

Official Nintendo Switch homebrew downloads and automatic update channel.

## Install once

Download **SystemBreach-1.2.0.zip** from [Releases](https://github.com/monster-hub14/SystemBreach-Releases/releases/latest). Close System Breach and copy the complete **switch** folder to your SD card root, merging/replacing files. Keep `/switch/SystemBreach/` and install every file. Launch **System Breach** from hbmenu as usual.

The installer adds a stable launcher and a verified game slot. Do not replace the launcher with the separate `SystemBreachGame.nro` asset; that file is for the updater.

## Future updates

The game checks GitHub when opened with internet access. New stable releases download over Wi-Fi into a separate slot. A verified update waits for the main menu and a five-second restart countdown. **B** postpones. Games, lobbies and joining are never interrupted.

**Check for Updates** offers **A** check/install, **X** automatic updates on/off, **Y** restore the previous verified version, **B** back/later. Restoring a backup turns automatic updates off until you turn them back on.

The old version is retained. The launcher verifies payloads and can recover from a damaged selection or a failed start before the first game frame. Reopen through hbmenu if your loader cannot restart automatically. Reinstall the complete ZIP if neither slot is valid.

LAN play works offline. Internet is only needed for updates. Client consoles need no GitHub accounts, Nintendo accounts or Nintendo Switch Online. Use matching game versions for LAN.

## Assets

- `SystemBreach-VERSION.zip`: complete first-install/recovery installer.
- `SystemBreachGame.nro`: automatic game-update payload.
- `update.txt`: version, size and SHA-256 descriptor.
- `SHA256.txt`: download checksums.

Only published stable releases enter the automatic channel. Source and debug files remain private. These are community homebrew builds, not Nintendo software. Physical Switch update/relaunch testing is still required for the first updater release.
