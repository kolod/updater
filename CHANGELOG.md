# Changelog

All notable changes are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[Semantic Versioning](https://semver.org/).

## [0.4.0] - 2026-12-15

### Added

- Bridges ZP is in the catalog: it can be installed and updated like the other managed apps.

## [0.3.0] - 2026-12-05

### Added

- A Launch button on the card of an installed app that is up to date, and right after it is installed or updated.

## [0.2.1] - 2026-12-05

### Fixed

- Installing an app whose release publishes a checksum file (Updater itself, Hentai Reader) failed with "Unexpected response from GitHub". The checksum file lists the APK, but the app looked for the checksum file's own name. Note: Updater 0.1.0 and 0.2.0 contain this bug and cannot update themselves; install 0.2.1 once by hand.

## [0.2.0] - 2026-12-05

### Added

- DCIM Organizer is in the catalog: it can be installed and updated like the other managed apps.

## [0.1.0] - 2026-11-22

### Added

- Check the managed apps for new versions on GitHub Releases (manual launch and button only).
- Download, verify (SHA-256, package, version, signature) and install updates through the system installer.
- The updater updates itself.
- Hentai Reader is shown and checked only while it is installed; while it is absent there is no row and no network request about it.
