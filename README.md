<div align="center">

</div>

# Aether

> **Not actively maintained.** I don't play Monster Hunter: World anymore, so Aether isn't getting new features. The last release still installs and updates the same way, and I still read issues.


**[<kbd>🚀 Install</kbd>][Installation]**
**[<kbd>🕹 Features</kbd>][Features]**
**[<kbd>🤝 Party Sync</kbd>][PartySync]**
**[<kbd>❓ FAQ</kbd>][FAQ]**

[![Badge Version]][Releases]
[![Badge Downloads]][Releases]
[![Badge Platform]][Releases]
[![Badge License]][License]


A clean, fast overlay for **Monster Hunter: World** on PC. 
Aether only **reads** the game. It never changes it, injects into it or hooks it, so it can't break your game or your save.

<img src="docs/overlay.jpg" alt="Aether in game: monster, buffs, team damage and the hunt recap"/>

## Requirements

- Monster Hunter: World on Steam (Windows 10 or 11)
- The game in **Borderless** or **Windowed** mode. 
- [.NET Framework 4.8](https://dotnet.microsoft.com/download/dotnet-framework/net48). Windows 10 and 11 already have it.

## Installation

1. Download **`Aether.exe`** from the [latest release][Releases] and run it.
2. It installs itself (no admin rights needed), so from then on you find it by searching
   "Aether". You can delete the downloaded file.
3. Start the game and Aether in any order. Aether finds the game on its own.

> Windows may warn you because Aether isn't signed. Click **More info**, then **Run anyway**.

**Prefer a folder instead?** Download `Aether-x.y.z-portable.zip`, extract it anywhere and run `Aether.exe` from it.
Everything stays in that folder and nothing is installed. delete the folder to uninstall Aether.

Aether **updates itself**. When a new version is out it downloads it, checks it, and shows you the changelog.
To remove it, uninstall it like any app: **Settings > Apps**, or Control Panel. Your save backups are kept.

## Features

### Monster Widget

<img src="docs/monster-widget.png" alt="Monster widget" align="right" width="420"/>

- Health, enrage timer and stamina of the monster you're fighting
- **Parts**: how close each one is to breaking
- **Ailments**: poison, paralysis, sleep, stun and more
- Weaknesses, crowns, tenderized parts, and a gold marker on the health bar where the monster can be captured
- Follows the monster you **lock onto**, or the one you pin on the map

<br clear="right"/>

### Team Widget

<img src="docs/team-widget.png" alt="Team damage widget" align="right" width="360"/>

- Quest clock with the quest's time limit and party deaths
- For up to 4 hunters: weapon, damage, damage per second and sharpness
- Counts **every monster**, including expeditions, only when your friends run Aether too
- The Aether logo next to a name means that hunter runs Aether too. A `~` means only their quest-target damage is known, and `—` means
  the game keeps no number for them (see [Party sync][PartySync])

<br clear="right"/>

### Player Widget

<img src="docs/buffs-widget.png" alt="Buffs widget" align="right" width="560"/>

- **Sharpness** bar, with your possible sharpness levels, and hits left for that colour
- Buffs, debuffs and weapon timers (Charge Blade, Insect Glaive, Long Sword, Switch Axe) with time left

<br clear="right"/>

### Sharpen reminder

<img src="docs/sharpen-alert.png" alt="The sharpen reminder" width="560"/>

A joke, hardcoded for my friend, Senji: when his weapon is way too dull for a hunt, a huge hazard container takes over the top of his
screen and roasts him, a bit meaner every 20 seconds, until he sharpens it

### Hunt recap

<img src="docs/hunt-recap.png" alt="Hunt recap" align="right" width="380"/>

- Shows when the quest ends: result, stars, quest time, deaths, and each monster with how it went down
- Every hunter ranked by damage, with their share and damage per second

<br clear="right"/>

### Layout editor

Press **Scroll Lock** in game, or click **Edit layout** in the Aether window. 

<img src="docs/layout-editor.jpg" alt="Layout editor"/>

- **Drag** a widget to move it. It snaps to the screen edges, the centre lines and the other widgets.
- **Drag the corner** or **scroll** to resize. Double-click resets the size.
- Show or hide widgets from the toolbar, or with the eye on a widget's tab.
- Hold **Shift** to place freely. **Esc** or **Done** when you're finished. 

### The Aether App

<img src="docs/app.png" alt="Aether window" align="right" width="460"/>

Every setting is one click and applies instantly.

- **Open with the game**: Aether waits quietly in the background and opens when the game starts
- **Hide while a game menu is open**, so widgets wont cover the map
- **Discord Rich Presence**: your area, the monster and its health, and how the quest ended all for discord 
- **Save backups**: zips your saves when the game closes, in case one gets corrupted
- A **Log** tab and a **Report a bug** button if something looks wrong

<br clear="right"/>

### Keyboard

The layout editor and hide keys can be changed in **Settings > Keyboard**.

| Key | What it does |
| --- | --- |
| <kbd>Scroll Lock</kbd> | Open or close the layout editor |
| <kbd>F1</kbd> | Hide or show every widget |
| <kbd>F5</kbd> | Copy the team's damage split to the clipboard |
| <kbd>F6</kbd> <kbd>F7</kbd> <kbd>F9</kbd> <kbd>F10</kbd> | Copy hunter 1, 2, 3 or 4's damage |

## Party sync

Monster Hunter: World only gives the **host's** game the exact part and ailments, and it keeps **no damage
numbers at all on expeditions**. Aether fills those gaps in by sharing between everyone in the party who runs it, through
the SmartHunter sync server. It's on by default and only sends a hashed lobby ID, hunter names, damage and monster data.

| Who runs Aether | Monster parts and ailments | Team damage in quests | Team damage on expeditions |
| --- | --- | --- | --- |
| Everyone | ✅ Exact, from the host | ✅ Every monster | ✅ Everyone |
| The host, not everyone | ✅ Exact for the host | ✅ Quest targets for all, every monster for Aether users | Aether users only, others show `—` |
| Not the host | ⚠️ Your game's estimate, Aether tells you | ✅ Quest targets for all, every monster for Aether users | Aether users only, others show `—` |
| Only you, solo | ✅ Exact (you're the host) | ✅ | ✅ |

The more of your party runs Aether, the more you see. Friends who don't want an overlay can still help: with
**Show widgets** off (Settings > Look and behavior), Aether draws nothing but keeps reading and sharing.

## FAQ

**Can I get banned?**
Aether only reads the game's memory, the same way HunterPie and SmartHunter always have. It doesn't modify the game or
inject anything into it. World has no anti-cheat for overlays like this, but as with any third-party tool, use it at
your own risk.

**The widgets don't show up.**
Set the game to Borderless or Windowed. If they still don't show, check the card at the top of the Aether window: it
says what's wrong.

**The game updated and Aether stopped working.**
Aether finds the game's data again after most updates by itself. If it can't, it tells you, and an update for Aether
usually follows.

**My antivirus flags it.**
Reading another program's memory looks suspicious to some antivirus tools. Aether is open source: the code is all here.

## Building

```powershell
.\build.ps1 -Version 0.0.0      # build, run the self-test, the app goes in dist\
```

Needs Visual Studio 2022 or the .NET SDK with the .NET Framework 4.8 targeting pack.

## Credits

Aether started as a fork of [SmartHunter](https://github.com/gabrielefilipp/SmartHunter) by r00telement, gabrielefilipp
and dragonyue0417. Memory addresses and game data are checked against [HunterPie](https://github.com/HunterPie/HunterPie).

## Made by

Noah ([@noahwaseaten](https://github.com/noahwaseaten)), in Sofia. Everything else I make is on [noahwaseaten.com](https://noahwaseaten.com). The full story of how Aether came together is [on there too](https://noahwaseaten.com/projects/aether).

Bugs and ideas: open an issue here, write to [contact@noahwaseaten.com](mailto:contact@noahwaseaten.com), or find me on Discord as `noahwaseaten`.

<!------- { Summary } ------>
[Installation]: #installation
[Features]: #features
[PartySync]: #party-sync
[FAQ]: #faq

<!------- { Links } -------->
[Releases]: https://github.com/noahwaseaten/Aether/releases/latest
[License]: LICENSE.txt

<!------- { Badges } ------->
[Badge Version]: https://img.shields.io/github/v/release/noahwaseaten/Aether?color=E2C27A&label=Version
[Badge Downloads]: https://img.shields.io/github/downloads/noahwaseaten/Aether/total?color=2E3036&label=Downloads
[Badge Platform]: https://img.shields.io/badge/Windows-10%20%7C%2011-2E3036?logo=windows&logoColor=white
[Badge License]: https://img.shields.io/github/license/noahwaseaten/Aether?color=A39C8C
