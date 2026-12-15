# Tuckbar

A Mac menu bar app that tucks menu bar icons out of sight. A chevron and a thin divider sit in the menu bar. Icons left of the divider hide when you click the chevron and come back when you click it again.

**[Download the latest version](https://github.com/ozgurdesign/tuckbar/releases/latest)**

## What it does

- **Hide or show** icons with one click on the chevron. It points left while icons are hidden.
- **Hides again on its own** 10 seconds after icons appear, and waits while the pointer is in the menu bar. Change the delay or turn it off in Settings.
- **Hover to show.** Optional. Rest the pointer on the menu bar near the chevron. With more than one display, this works on the display that holds the chevron.
- **Always-hidden section.** Optional. A second, fainter divider keeps the icons left of it hidden until you Option-click the chevron.
- **Launch at login**, on by default once Tuckbar runs from Applications.

No Dock icon, no network access, nothing collected.

## Download

Each release has one disk image, `Tuckbar-<version>.dmg`. It runs on macOS 14 Sonoma through macOS 26, on Apple silicon and Intel. It is signed with a Developer ID and notarized by Apple.

The "Source code" links GitHub adds to every release only contain this README and the licence. The app is the `.dmg`.

## Set up

1. Open the disk image and drag Tuckbar to Applications, then open it.
2. Hold ⌘ and drag the divider (or the icons) so the icons you want hidden sit left of it. The chevron stays right of the divider.
3. Click the chevron.

Right-click the chevron for Settings and Quit. Opening Tuckbar again from Finder or Spotlight also shows Settings.

## macOS 27

macOS has no way for an app to hide another app's menu bar icon. Tuckbar makes the divider very wide, which pushes the icons to its left past the edge of the screen. macOS 27 changed how the menu bar lays out icons, and this no longer hides anything there.

## Credit

The idea and the wide-divider technique come from [Hidden Bar](https://github.com/consolelabs/hidden) by Dwarves Foundation and Console Labs (MIT). Tuckbar is a separate app and contains none of its code.

## About this repository

This repository hosts releases only. The source code is not public, and issues and pull requests are turned off.

## Licence

Tuckbar by [Oz Gultekin](https://ozgur.ca) is licensed under [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/). See [LICENSE](LICENSE).
