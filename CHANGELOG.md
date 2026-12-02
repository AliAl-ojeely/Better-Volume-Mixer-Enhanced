# Changelog

Fork-specific changes only. See the [upstream project](https://github.com/0Allu/better-volume-mixer) for original development history.

## 1.6.4.2 - Fullscreen & Smart Dismissal

### Added
- Independent **Close on app switch** setting.
- Foreground-window transition tracking after the opening transition settles (350 ms initial grace period).

### Retained from 1.6.4.1
- Independent **Close on outside click** setting.
- Non-blocking outside-click monitoring with exclusions for the mixer and its associated UI.
- Original focus-loss option, audio engine, appearance and upstream functionality.

### Compatibility
- Recommended: disable **Close when focus is lost**, enable **Close on outside click** and **Close on app switch**.
- Successfully compiled and exercised in the maintainer's local Windhawk installation; wider compatibility and exclusive fullscreen remain unverified.
- The fork keeps the existing local mod ID `better-volume-mixer-outside-click`.

## 1.6.4.1 - Outside Click Fix

- Added outside-click dismissal independent of foreground activation.
- Preserved upstream v1.6.4 behavior and attribution.

## 1.6.4 - Upstream baseline

- Original Better Volume Mixer by 0Allu. See the upstream repository for its release history.
