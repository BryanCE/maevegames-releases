<p align="center"><img src="MaeveGames-Logo.png" alt="Maeve's Games" width="320"></p>

# Maeve's Games releases

Downloads for Maeve's Games, learning games for a three-year-old.

## Download the game

Get the installer for your computer from the **[latest release](https://github.com/BryanCE/maevegames-releases/releases/latest)**.

| Computer | Download |
|---|---|
| Windows 10 or 11 | `maevegames-setup.exe` |
| Linux Mint 21, Ubuntu 22.04, Debian 12, or newer | `maevegames_<version>_amd64.deb` |

Both need a 64-bit CPU from 2013 or newer.

### Windows

Run `maevegames-setup.exe`. It asks:

- who it is for: just you, or everyone who uses the computer. Everyone needs an administrator's permission.
- which folder to put the game in
- which shortcuts to make: the Start menu, the desktop, both or neither

The installer is not code-signed, so Windows SmartScreen may say "Windows protected your PC". Click **More info**, then **Run anyway**.

Run the installer again at any time to update or repair the game, change its shortcuts or uninstall it. To change the folder or who it is for, uninstall it and install it again.

### Linux

Double-click the `.deb` to open it in the software manager, or install it from a terminal in the folder you downloaded it to:

```
sudo apt install ./maevegames_<version>_amd64.deb
```

Put the version you downloaded in place of `<version>`. The game is then in the applications menu.

## Update

In the game, choose **Help > Check for updates**. It downloads the new installer and runs it. On Windows the update goes in when the game closes. Linux asks for your password. Players, stars and trophies are kept.

**Version 0.0.11 or older:** Maeve's Games now comes as an installer, so download it from the latest release and run it once. Players, stars and trophies carry over. If you played from the zip or the tarball, you can delete that copy afterwards. The zip and tarball on each release are only there so these versions can still update themselves.

## Uninstall

- On Windows, use Windows Settings, the Start menu, or **Help > Uninstall** in the game.
- On Linux, use the software manager, or **Help > Uninstall** in the game.

Uninstalling keeps players, stars and trophies, so they are there if you install the game again. To delete them too, choose to delete everything when you uninstall. If Windows has the game installed for everyone, that deletes the players of every account on the computer.

On Linux, only **Help > Uninstall** in the game can delete everything. The software manager leaves the folder `~/.config/maevegames` behind, with the players, stars, trophies and downloaded voices in it.

## Voice packs

The game downloads these itself when you pick a voice. To download one by hand:

| Voice | Download |
|---|---|
| Adrian | [adrian.zip](https://github.com/BryanCE/maevegames-releases/releases/download/voices/adrian.zip) |
| George | [george.zip](https://github.com/BryanCE/maevegames-releases/releases/download/voices/george.zip) |
| Hannah | [hannah.zip](https://github.com/BryanCE/maevegames-releases/releases/download/voices/hannah.zip) |

All packs and `voices.json` are on the **[voices release](https://github.com/BryanCE/maevegames-releases/releases/tag/voices)**.

## What is in this repo

- **Installers** are on the releases tagged `v<version>`.
- **Voice packs** are on the `voices` release: `voices.json` lists each voice with its zip, size and sha256, and the game downloads the packs from there. The game has one voice built in; the others come from here.
- **Voice sources** are under `voices/<name>/`: the MP3 clips and `manifest.json` for each downloadable voice. `make voice` in the game repo regenerates them, and `just voices` there zips them and uploads the changed packs.
- **Retired voices** are under `archive/voices/<name>/`: their clips are kept but not packed or released.

This repo sits next to the game repo, as `../maevegames-releases`, so the game repo's tools can find `voices/`.

What changed in each version is in [CHANGELOG.md](CHANGELOG.md).
