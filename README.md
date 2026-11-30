# Clearo

Clearo is an offline Mac cleanup app for macOS 13 or later.

## Download

Website: **https://kssp-apps.github.io/clearo-app/**

| Your Mac | Download |
|---|---|
| Apple silicon (M1 or later) | [Clearo-1.0.0-AppleSilicon.dmg](https://github.com/kssp-apps/clearo-app/releases/latest/download/Clearo-1.0.0-AppleSilicon.dmg) |
| Intel | [Clearo-1.0.0-Intel.dmg](https://github.com/kssp-apps/clearo-app/releases/latest/download/Clearo-1.0.0-Intel.dmg) |

To check which Mac you have, open the Apple menu and choose About This Mac. "Chip: Apple M…" means Apple silicon; "Processor: Intel" means Intel.

1. Open the DMG and drag **Clearo** into **Applications**.
2. The first time you open it, right-click Clearo and choose **Open**. The app isn't notarized by Apple, so macOS asks once.

## Features

- **Folder scan** across nine themed sections: Quick Scan, Cleanup, Clutter, Applications, Performance, Protection, Storage Map, Cloud Files, Advanced Tools
- **Duplicate review** with keep rules: original name, newest, oldest, shortest path, first found
- **Move to Trash or Quarantine** after a confirmation, with re-checks before each move and a restore option
- **Advanced Tools:** apps and leftovers, startup items, developer junk, system caches, privacy, processes, updates, maintenance, snapshots, big files
- **Menu-bar monitor** for CPU and RAM

## Privacy and safety

- **Offline:** Clearo works fully offline and uploads nothing. Only the Updates tool contacts Apple and Homebrew to check for updates, with Homebrew analytics off.
- **Scanning is read-only:** a scan never changes your files.
- **You decide what moves:** files go only to the Trash or Quarantine, and only after you confirm.

## Requirements

- macOS 13 Ventura or later
- `/usr/bin/python3`, which comes with Apple's Command Line Tools

## Legal

- [Privacy Policy](PRIVACY.md)
- [Terms of Use](TERMS.md)
