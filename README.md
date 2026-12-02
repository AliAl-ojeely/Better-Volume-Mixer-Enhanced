# Better Volume Mixer Enhanced

[![Release](https://img.shields.io/badge/version-1.6.4.2-blue)](https://github.com/AliAl-ojeely/Better-Volume-Mixer-Enhanced/releases)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![Windhawk](https://img.shields.io/badge/platform-Windhawk-555)](https://windhawk.net/)

An independently maintained fork of [Better Volume Mixer by 0Allu](https://github.com/0Allu/better-volume-mixer) for Windows 11 and Windhawk, with improved fullscreen compatibility and smarter popup dismissal.

> This is an unofficial fork, not a separate listing in the official Windhawk catalog. Based on upstream v1.6.4. The original author, source history, license and donation link are preserved.

![Original Better Volume Mixer interface](assets/better-volume-mixer.png)

## What's enhanced

| Feature | Behavior |
| --- | --- |
| Fullscreen compatibility workaround | Keep the popup open when Windows refuses initial foreground activation, using the settings below. |
| Close on outside click | Dismiss the mixer when clicking the taskbar, desktop or another window. |
| Close on app switch | Dismiss when the foreground application changes after the opening transition settles, including supported Alt+Tab transitions. |
| Existing functionality | Retains the original audio engine, design, themes, transparency, animations and controls. |

The original focus-loss option remains available. The two new dismissal options work independently of it. Native context menus retain their normal dismissal behavior.

## Installation

1. Install [Windhawk](https://windhawk.net/) and its development tools if prompted.
2. Download or open [`better-volume-mixer.wh.cpp`](better-volume-mixer.wh.cpp) from this repository or the release's source archive.
3. Disable the official Better Volume Mixer mod if it is installed. Do not run both versions together.
4. In Windhawk, choose **Create a New Mod** (or edit an existing copy of this enhanced fork). Replace the entire editor contents with the downloaded source, then save.
5. Click **Compile Mod**. After successful compilation, enable the mod and click **Exit Editing Mode**.
6. Open the mod's **Settings** and apply the configuration below. Click the mixer speaker icon in the system tray to open it. If hidden, drag it out of the tray overflow.

The mod ID is `better-volume-mixer-outside-click`. It appears as **Better Volume Mixer (Outside Click & App Switch Fix)** in Windhawk. Existing users of this local fork can update the same mod without changing its ID.

### Recommended settings

| Setting | Value |
| --- | --- |
| Close when focus is lost | **Off** (required for the fullscreen workaround) |
| Close on outside click | **On** |
| Close on app switch | **On** |
| Enable animations | Your preference |
| Background opacity | Your preference |

These settings are important: the upstream focus-loss behavior can dismiss the popup before it has finished opening. The source retains its existing defaults, so check the three dismissal options manually after installation.

## Original features

- Master and per-app volume controls; playback device switching and optional communication-device switching.
- Mute controls, middle-click mute, wheel adjustment, optional alert sound and a tray volume indicator.
- Exact volume entry, keyboard controls, app pinning, custom names and default volumes, temporary and persistent app hiding.
- Compact mode, light/dark/system themes, Windows 10/11 visual styles, blur, transparency, animations and configurable apps per page.
- Full-name tooltips and access to the classic Sound control panel.

For a single volume icon, the original project recommends [Taskbar tray system icon tweaks](https://windhawk.net/mods/taskbar-tray-system-icon-tweaks).

## Compatibility and limitations

- The enhanced v1.6.4.2 source was compiled and exercised successfully by the fork maintainer in their local Windhawk environment. Broad Windows, multi-monitor, DPI and game compatibility have not been independently validated.
- Exclusive fullscreen games can prevent ordinary Win32 windows from appearing above them; the fork does not guarantee an overlay in every game.
- Elevated applications, custom shells and transitions that do not change the foreground window may affect behavior.
- Updates are manual: this fork is not automatically delivered by the official Windhawk catalog.

## Credits and license

- **Original author:** [0Allu](https://github.com/0Allu) — [upstream repository](https://github.com/0Allu/better-volume-mixer), [official Windhawk mod](https://windhawk.net/mods/better-volume-mixer).
- **Enhanced fork maintainer:** [AliAl-ojeely](https://github.com/AliAl-ojeely).
- Original design, screenshots, source code and upstream functionality are credited to 0Allu. Support the original author at [Ko-fi](https://ko-fi.com/0allu).

Distributed under the original [MIT License](LICENSE). Copyright (c) 2026 Allu. See [CHANGELOG.md](CHANGELOG.md) for fork-specific changes.
