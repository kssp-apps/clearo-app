# Privacy Policy

**Effective date:** 30 November 2026
**Applies to:** Clearo for macOS, version 1.0.0 and later

Clearo runs entirely on your Mac. It has no accounts, no servers and no analytics.

## What Clearo collects

Nothing. Clearo does not collect, store, sell or share any personal data. It contains:

- no analytics or telemetry
- no crash reporting
- no advertising
- no tracking

## What Clearo reads on your Mac

To do its job, Clearo reads information locally, and it stays on your Mac:

- **File and folder details** for the folders you choose to scan: names, sizes, dates and file contents. Contents are read only to find exact duplicates, by comparing checksums.
- **System information:** disk space, memory, CPU load, battery, running processes, installed apps, startup items, and cache, log and browser-data locations.
- **Privacy permissions:** if you grant Full Disk Access, the Permissions tool reads the list of permissions macOS has granted to apps.

Clearo sends none of this anywhere.

## What Clearo stores

- **Size cache:** a cache of folder sizes, to make scans faster, at `~/Library/Caches/Clearo/sizes.json`. It expires after 10 minutes.
- **Quarantine:** a `.clearo-quarantine` folder, with its own index, inside a folder you scanned. It is created only when you choose to quarantine files.
- **Protection rules:** an optional `.clearo-protect` rules file that you create yourself.
- **App preferences:** such as your duplicate keep rule, stored in standard macOS user defaults.

You can delete any of these at any time.

## Network use

Clearo works fully offline. The only feature that uses the internet is the **Updates** tool, and only when you open it:

- It runs Apple's `softwareupdate -l` to check for macOS updates.
- If Homebrew is installed, it runs `brew outdated` to check your installed packages.

Those requests go directly to Apple or Homebrew under their own privacy policies. Clearo turns Homebrew analytics off for every command it runs, and it uploads no data of its own.

## Changes to your files

- **Scanning:** Scanning is read-only.
- **Moving files:** Files move only after you confirm, and only to the macOS Trash or Clearo's Quarantine, where they can be restored.
- **Permanent deletion:** The only permanent deletion is **Empty Trash**, and it asks you to confirm first.

## Children

Clearo collects no data from anyone, including children.

## Changes to this policy

Updates to this policy will be posted in this repository with a new effective date.

## Contact

For questions, open an issue at https://github.com/kssp-apps/clearo-app/issues.
