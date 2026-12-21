# Gear Checklist 1.6

**WoW Forever • Windows x64 • Created by karda**

Plan a dungeon run, compare upgrades and track what each character still needs. Gear Checklist includes 30 builds across nine classes, each with Pre-Raid and T1 gear.

[Download the Windows installer](https://github.com/zuhstyy/Gear-Checklist/releases/download/v1.6/Gear-Checklist-1.6-Setup.exe) · [Release notes](CHANGELOG.md)

![Gear Checklist with the class and spec menus, equipped model, targets and item comparison](preview.png)

## Get started

1. Close older copies and run **Gear-Checklist-1.6-Setup.exe** once. Use Windows 10 or 11 x64 with .NET Framework 4.8. WebView2 setup needs internet access if the runtime is missing. Windows may warn because Setup has no trusted publisher signature. Keep your security settings enabled.
2. Open Gear Checklist from Start. Your existing 1.0 profiles are available automatically. Version 1.0 requires this one-time installation. If you already use 1.1 or later, open **Updates**, enable automatic updates and choose **Check now**. Close the app once the update is ready, wait for Setup to finish and reopen from Start.
3. Choose **+ Character**, then select **Class** and **Spec**. Each character remembers the last spec you selected for each class.
4. Pick **Pre-Raid** or **T1**. Tick items you own. To share a run, select a location and choose **Share farm list**. Copy the result into guild chat or Discord.

Use the in-app FAQ for quest steps, gear imports, 3D previews and backups. Select **Compare tiers** to see and print both lists for your current build.

## Reading gear

Hover or Tab to preview an item. Press Escape to dismiss. The table compares the recommended BiS item with the selected swap before enchants. Bold stats highlight common priorities for your spec. Icons load from Wowhead (wow.zamimg.com) and WOWTBC (sunderarmor.com). Requests identify the icon being loaded. A slot symbol appears when a picture is unavailable.

## Included builds

| Class | Specs and builds |
| --- | --- |
| Druid | Balance, Feral DPS, Feral Tank, Restoration |
| Hunter | Beast Mastery, Marksmanship, Survival (ranged), Survival (melee) |
| Mage | Arcane, Fire, Frost |
| Paladin | Holy, Protection, Retribution, Shockadin |
| Priest | Discipline, Holy, Shadow |
| Rogue | Assassination, Combat, Subtlety |
| Shaman | Elemental, Enhancement, Restoration |
| Warlock | Affliction, Demonology, Destruction |
| Warrior | Arms, Fury, Protection |

## Saves and privacy

The app saves profiles on your PC under `%LOCALAPPDATA%\GuildKit` for compatibility with earlier versions. Use **Import & backup → Save backup** before changing PCs. Restoring a backup replaces local profiles. Each guildmate has a separate collection.

The checklist works offline. The 3D preview needs WebGL and internet access. It requests the viewer and models from wow.zamimg.com and jQuery from code.jquery.com. Appearance requests identify the models and gear being loaded. Character names and checklist progress stay on your PC unless you choose to share them.

## Track loot without another addon (beta)

1. Select the same character in Gear Checklist and WoW Forever.
2. If chat logging is off, type `/chatlog` in WoW. Check the confirmation in chat. This setting also records whispers and other chat on disk.
3. Choose **Track loot → Start tracking** before looting. Leave Gear Checklist open. For custom installations, choose `_forever_\Logs\WoWChatLog.txt`.
4. Stop tracking before switching characters in WoW. The app cannot tell who is playing from a personal loot line alone. Switching checklist profiles or closing the app stops the tracker. Use `/chatlog` again in WoW to turn game logging off.

Tracking starts at the end of the log. Only new English personal loot messages with recognizable gear links or unique bracketed item names count. Gear Checklist checks every second, but WoW can delay writing messages. Local processing only. No log upload. Tested with simulated lines, not a live loot drop. ONEFORALL sync remains available as a fallback.

## Import a character

Gear Checklist scans common local WoW Forever folders for ONEFORALL character saves. Type `/reload` in WoW or log out. In **Import & backup**, select the character, check the suggested build, then confirm the profile. Your game files are read only. The app checks linked characters once a minute while open. Matching items from equipment and bags are added without removing previous checks. Bank snapshots are optional. Select **Stop syncing** to disconnect. If a character is missing, choose the account-wide `_forever_/WTF/Account/<account>/SavedVariables/OneForAll.lua` file.

Without ONEFORALL, expand **Import without ONEFORALL** and follow the copy and paste steps. This fallback was tested with simulated game APIs.

## Automatic updates

Automatic updates are enabled by default. Starting in version 1.3, a verified upgrade offers **Install now** or **Install on exit**. After installation, open Gear Checklist from Start.

When a build is selected, the app requests its public WOWTBC.GG guide if no recent cached copy exists. Both tiers refresh together. The active build is checked every six hours while the app runs. Wrong-spec and incomplete responses are rejected. New items may lack 3D or quest data until an app release. Manual imports take priority for the session. ONEFORALL remains a bundled reference.

GitHub supplies app updates. The app checks a signed manifest and installer hash before staging a newer release for installation on exit. Use **Updates** to pause automatic checks and installation or check manually. These requests reveal the requested build to WOWTBC and your network address to the hosts. No account or profile upload is required.

## Data and limitations

The December 20, 2026 snapshot uses [WOWTBC.GG](https://wowtbc.gg/warcraftforever/bis-list/) and [ONEFORALL 6.19.1](https://www.curseforge.com/wow/addons/oneforall-forever/files/10467548), which derives its rankings from WOWTBC. Quest prerequisites come from ONEFORALL's QuestieDB Forever records. Some alternatives lack complete quest or source details.

The preview uses [Wowhead's Forever viewer](https://www.wowhead.com/forever/dressing-room) and [Wago.tools appearance records](https://wago.tools/db2/ItemAppearance?build=1.60.1.71542). Preview combinations do not enforce in-game race and class eligibility. Jewelry and trinkets have no visible model. Comparisons show item stats before buffs or enchants. They do not simulate combat.

## Report an issue

Include the app version, class, spec, phase, race, gender and steps to reproduce. For a gear issue, include the item name or ID. Remove character names and other private details from screenshots. Do not post your save or backup file.












