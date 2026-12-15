# WiiRevs Pit Lane

Launcher, downloader, and updater to get the latest [WiiRevs](https://wiirevs.com) ports directly on your Wii.

![WiiRevs Pit Lane main menu with live gameplay background](images/pitlane-menu.png)

## Download

Get `pitlane.zip` from [Releases](../../releases/latest).

## Install

1. You need a Wii with the [Homebrew Channel](https://wiibrew.org/wiki/Homebrew_Channel) and a FAT32 SD card. [Wii Hacks Guide](https://wii.hacks.guide) explains how.
2. Unzip `pitlane.zip` to the root of your SD card. That gives you `apps/wiirevs_launcher/`.
3. Start **WiiRevs Pit Lane** from the Homebrew Channel.

## Features

- **Browse & filter**: Switch between **New & Updates**, **Installed**, **Active**, **All**, **Main**, and **Bonus** — with full-screen gameplay backgrounds as you step through games.
- **Download & update on Wii**: Fetches the latest catalog from [wiirevs.com](https://wiirevs.com), downloads releases directly from GitHub over HTTPS (verified with X.509 certificate validation and SHA-256 checksums), and extracts into `apps/` and `wiirevs/` while preserving your existing saves, settings, and NVRAM files.
- **Play & return**: Launch any installed port directly from Pit Lane. Quitting a game returns straight back to Pit Lane.
- **Ignore & Uninstall**: Hide games you aren't interested in from update lists, or uninstall an app while keeping its ROMs and saves intact.
- **News & self-updates**: Read release announcements in-app and update Pit Lane itself when a new version is published.

| Browse | Game details | News |
|---|---|---|
| <img src="images/pitlane-browse.png" width="250" alt="Browsing WiiRevs games"> | <img src="images/pitlane-game.png" width="250" alt="Game details and Play menu"> | <img src="images/pitlane-news.png" width="250" alt="WiiRevs Pit Lane news"> |

## Controls

- **Wii Remote** (upright or sideways, detected automatically): D-pad moves, **A / 1** selects, **B / 2** goes back (or prompts to quit at the top level), **HOME** hides/shows the menu (hold **HOME** to jump to the top level).
- **Classic Controller / GameCube Controller**: D-pad moves, **A** selects, **B** goes back, **HOME / Z / Start** hides/shows the menu.
- While the menu is hidden, press **D-pad** to browse full-screen game screenshots.

## Don't redistribute or repackage

Only download WiiRevs releases from this repo's [Releases](../../releases/latest) page or via the [WiiRevs Pit Lane](https://github.com/wiirevs/pitlane) app. The files can't be redistributed or repackaged, so don't share copies, put them in other packs, collections or channel/forwarder injects, or modify the release. We can only help with official releases installed as described above, and a copy from elsewhere may be an old release whose bugs are fixed in the latest release.

## Feedback

Found a problem or have a query? Use [Issues](../../issues) or [Discussions](../../discussions).

## More

All the games: [wiirevs.com](https://wiirevs.com)

Nintendo and Wii are trademarks of Nintendo. WiiRevs isn't affiliated with or endorsed by Nintendo.
