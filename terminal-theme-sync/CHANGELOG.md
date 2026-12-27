# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.3] - 2026-12-27

### Changed

- Removed unnecessary error handling and type checks, as requested in the
  extensions.gnome.org review.

## [1.0.2] - 2026-12-11

### Added

- GNOME Shell 51 support.

## [1.0.1] - 2026-11-12

### Fixed

- The preferences window failed to open with
  `TypeError: Object is of type Gtk.Label - cannot convert to
  AdwPreferencesGroup`. The intro text is now the description of a preferences
  group, so every child added to the page is a group.

## [1.0.0] - 2026-11-12

### Added

- Initial release.
- Keeps GNOME Terminal profile background, text and (optionally) the 16-color
  palette in sync with the system light/dark color scheme.
- Applies changes to already open terminal windows.
- Per-profile snapshot and restore of the original colors on disable, pause,
  unmanage or manual restore.
- Preferences for light/dark colors, profile scope, palette syncing, restore
  and reset.
- Default colors match GNOME Terminal's built-in **GNOME light** and
  **GNOME dark** schemes.
- Support for GNOME Shell 50.

### Changed

- Extension UUID is `terminal-theme-sync@jonathangn.github.io`.
- `install.sh` removes an existing `terminal-theme-sync@jonathan` installation
  when upgrading from the pre-release UUID.

### Fixed

- Validate configured colors and fall back to the schema default when a value
  is invalid.
- Do not record profile writes that failed (for example, keys locked by dconf
  policy) as applied.
- Keep restore state when a restore write fails, so it can be retried.
- The preferences' *Restore* button now turns syncing off, preventing the next
  theme change from saving already-synced colors as the originals.
- Default light and dark colors now match GNOME Terminal 3.58's built-in
  schemes exactly.
