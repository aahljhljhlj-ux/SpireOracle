# SpireOracle

> SpireOracle is a local timeline manager for Slay the Spire save files. It watches `.autosave` changes, records history snapshots, displays a run timeline, and can restore a previous snapshot back to the game save folder.

![SpireOracle screenshot](sample_zh.png)

## Download

Download the Windows release from GitHub Releases:

- `SpireOracle-win-x64.zip`

If you are viewing this repository locally, the same release archive is also included as:

- `SpireOracle-win-x64.zip`

## Quick Start

1. Download `SpireOracle-win-x64.zip`.
2. Extract the zip file.
3. Double-click `SpireOracle.exe`.
4. Confirm that SpireOracle detected your `Slay the Spire/saves` folder. If not, open Settings and select the `saves` folder manually.
5. Start or continue a run in Slay the Spire. When `.autosave` changes, switch back to SpireOracle to view the timeline.

## Features

- Detect or manually configure the Slay the Spire save folder.
- Watch `.autosave` file creation, modification, and deletion.
- Parse basic save information into local snapshots.
- Display run history as a timeline tree.
- Restore a selected snapshot back to the game save folder.
- Supports Chinese and English UI.

## Platform

- Current release: Windows x64
- Runtime data is stored in `%LOCALAPPDATA%\SpireOracle`.
- macOS and Linux builds are not currently provided.

## Screenshots

Chinese UI:

![Chinese UI](sample_zh.png)

English UI:

![English UI](sample_en.png)

## Notes

- This public repository is for release distribution only.
- Full source code is not included in this release repository.
- SpireOracle is a local tool and does not provide cloud sync.
