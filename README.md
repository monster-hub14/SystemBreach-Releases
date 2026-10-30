# System Breach

Official Nintendo Switch homebrew downloads and automatic update channel.

## Install once

Download **SystemBreach-VERSION.zip** (the latest version) from [Releases](https://github.com/monster-hub14/SystemBreach-Releases/releases/latest). Close System Breach and copy the complete **switch** folder to your SD card root, merging/replacing files. Keep `/switch/SystemBreach/` and install every file. Launch **System Breach** from hbmenu as usual.

The installer adds a stable launcher and a verified game slot. Do not replace the launcher with the separate `SystemBreachGame.nro` asset; that file is for the updater.

## Automatic updates are optional

Automatic updates are **on by default in version 1.2.0**. You can turn them off without affecting LAN multiplayer.

### Disable automatic updates

1. Launch **System Breach**.
2. On the main menu, select **Check for Updates** and press **A**.
3. Press **X** until the screen says **AUTOMATIC UPDATES: OFF**.
4. Press **B** to return to the menu.

The choice is saved on the SD card and stays off after restarting the app or Switch. While off, the app does not automatically check for or install new releases at startup. If a download was already running when you switched the setting off, close and reopen the app to stop that transfer.

### Update manually or turn automatic updates back on

With automatic updates off, open **Check for Updates** and press **A** to check and download a newer release. When it says the update is verified and ready, press **A** again to install and restart. Manual checks do not turn automatic updates back on.

To enable automatic updates again, press **X** until the screen says **AUTOMATIC UPDATES: ON**. Automatic checking resumes the next time you open the app.

**B during the restart countdown means “later this session”; it does not permanently disable automatic updates.** Use the X setting above for that.

## How enabled automatic updates work

When automatic updates are on, the game checks GitHub when opened with internet access. New stable releases download over Wi-Fi into a separate slot. A verified update waits for the main menu and a five-second restart countdown. **B** postpones. Games, lobbies and joining are never interrupted.

**Check for Updates** offers **A** check/install, **X** automatic updates on/off, **Y** restore the previous verified version, **B** back/later. Restoring a backup turns automatic updates off until you turn them back on.

The old version is retained. The launcher verifies payloads and can recover from a damaged selection or a failed start before the first game frame. Reopen through hbmenu if your loader cannot restart automatically. Reinstall the complete ZIP if neither slot is valid.

LAN play works offline. Internet is only needed for updates. Client consoles need no GitHub accounts, Nintendo accounts or Nintendo Switch Online. Use matching game versions for LAN.

## Assets

- `SystemBreach-VERSION.zip`: complete first-install/recovery installer.
- `SystemBreachGame.nro`: automatic game-update payload.
- `update.txt`: version, size and SHA-256 descriptor.
- `SHA256.txt`: download checksums.

Only published stable releases enter the automatic channel. Source and debug files remain private. These are community homebrew builds, not Nintendo software. Physical Switch update/relaunch testing is still required for the first updater release.
