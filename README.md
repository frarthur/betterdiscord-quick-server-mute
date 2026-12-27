<p align="right"><a href="README.fr.md"><kbd>&nbsp;🇫🇷&nbsp;Français</kbd></a></p>

# QuickServerMute

A [BetterDiscord](https://betterdiscord.app/) plugin that adds a one-click mute button to every server and folder in Discord's server bar. The mute state is shown at a glance with a color-coded bell.

![QuickServerMute demo](images/Discord_gif_mute-unmute.gif)

## Features

- One-click mute/unmute on every server
- Mute or unmute a whole folder at once
- Red bell when muted, orange for partially muted folders
- Muted icons are greyed out
- Button appears on hover for non-muted items
- Toast confirmation and keyboard support

## Requirements

- Discord Desktop (does not work in the browser version)
- [BetterDiscord](https://betterdiscord.app/) installed

## Installation

1. Copy `QuickServerMute.plugin.js` into the BetterDiscord plugins folder:
   - Windows: `%AppData%\BetterDiscord\plugins`
   - macOS: `~/Library/Application Support/BetterDiscord/plugins`
   - Linux: `~/.config/BetterDiscord/plugins`
2. In Discord, open **Settings → BetterDiscord → Plugins** and enable **QuickServerMute**.

## Usage

- Hover a server icon and click the bell to mute it; click again to unmute.
- Hover a folder and click its bell to mute all servers inside; click again to unmute them all.

A folder's bell is red when all its servers are muted and orange when only some of them are.

The plugin relies on Discord's internal, undocumented modules, so a Discord update can break it until it is updated. To diagnose an issue, open the developer console (`Ctrl+Shift+I`) and look for `[QuickServerMute]` messages.
