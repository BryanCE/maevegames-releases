<p align="center"><img src="MaeveGames-Logo.png" alt="Maeve's Games" width="320"></p>

# Maeve's Games releases

Downloads for Maeve's Games, learning games for a three-year-old.

## Download the game

**[Get the latest version](https://github.com/BryanCE/maevegames-releases/releases/latest)**: an installer for Windows, a Windows zip, and a Linux tarball for Linux Mint 21 and newer. Each needs a 64-bit CPU from 2013 or newer.

### Windows

Download `maevegames-setup.exe` and run it. It needs Windows 10 or 11 and no admin password. It puts the game in the Start menu and, if you like, on the desktop.

The installer isn't code-signed, so Windows SmartScreen may say "Windows protected your PC". Click **More info**, then **Run anyway**.

The game updates itself, so you only install it once. To remove it, uninstall Maeve's Games in Windows Settings like any other app. Her stars and trophies stay on the computer, and installing the game again brings them back.

To play without installing, download the Windows zip instead, unzip it anywhere and run `maevegames.exe`. It uses the same stars and trophies as the installed game.

## Voice packs

The game downloads these itself when you pick a voice. To download one by hand:

| Voice | Download |
|---|---|
| Adrian | [adrian.zip](https://github.com/BryanCE/maevegames-releases/releases/download/voices/adrian.zip) |
| George | [george.zip](https://github.com/BryanCE/maevegames-releases/releases/download/voices/george.zip) |
| Hannah | [hannah.zip](https://github.com/BryanCE/maevegames-releases/releases/download/voices/hannah.zip) |

All packs and `voices.json` are on the **[voices release](https://github.com/BryanCE/maevegames-releases/releases/tag/voices)**.

## What is in this repo

- **Game builds** are on the releases tagged `v<version>`.
- **Voice packs** are on the `voices` release: `voices.json` lists each voice with its zip, size and sha256, and the game downloads the packs from there. The game has one voice built in; the others come from here.
- **Voice sources** are under `voices/<name>/`: the MP3 clips and `manifest.json` for each downloadable voice. `make voice` in the game repo regenerates them, and `just voices` there zips them and uploads the changed packs.
- **Retired voices** are under `archive/voices/<name>/`: their clips are kept but not packed or released.

This repo sits next to the game repo, as `../maevegames-releases`, so the game repo's tools can find `voices/`.

What changed in each version is in [CHANGELOG.md](CHANGELOG.md).
