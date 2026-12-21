# Gear Checklist 1.0

**WoW Forever • Windows x64 • Created by karda**

Plan a dungeon run, compare upgrades and track what each character still needs. Gear Checklist includes 30 builds across nine classes, each with Pre-Raid and T1 gear.

[Download Windows 1.0](https://github.com/zuhstyy/Gear-Checklist/releases/download/v1.0/Gear-Checklist-v1.0-Windows-x64.zip) | [Printable gear lists](All-Spec-Gear-Lists.html) · [Release notes](CHANGELOG.md)

![Gear Checklist with the class and spec menus, equipped model, targets and item comparison](preview.png)

## Get started

1. Download **Gear-Checklist-v1.0-Windows-x64.zip** from Releases and extract the entire folder. Keep the DLLs next to **Gear Checklist.exe**.
2. Close any older copy, then open **Gear Checklist.exe**. This unsigned build requires .NET Framework 4.8 and [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/).
3. Choose **+ Character**, then select **Class** and **Spec**. Each character remembers the last spec you selected for each class.
4. Pick **Pre-Raid** or **T1**. Tick items you own. To share a run, select a location and choose **Share farm list**. Copy the result into guild chat or Discord.

Use the in-app FAQ for quest steps, gear imports, 3D previews and backups. To use the printable lists, download the HTML file and open it in your browser.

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

## Optional WoW addon

Copy the included GearChecklistPreview folder to your Forever client's Interface\AddOns directory. Enable it and type `/gkit export` to copy your equipped items. Paste the result into **Import & backup**. The desktop preview works without WoW. The optional addon has been tested with simulated game APIs only.

## Data and limitations

The December 20, 2026 snapshot uses [WOWTBC.GG](https://wowtbc.gg/warcraftforever/bis-list/) and [ONEFORALL 6.19.1](https://www.curseforge.com/wow/addons/oneforall-forever/files/10467548), which derives its rankings from WOWTBC. Quest prerequisites come from ONEFORALL's QuestieDB Forever records. Some alternatives lack complete quest or source details.

The preview uses [Wowhead's Forever viewer](https://www.wowhead.com/forever/dressing-room) and [Wago.tools appearance records](https://wago.tools/db2/ItemAppearance?build=1.60.1.71542). Preview combinations do not enforce in-game race and class eligibility. Jewelry and trinkets have no visible model. Comparisons show item stats before buffs or enchants. They do not simulate combat.

## Report an issue

Include the app version, class, spec, phase, race, gender and steps to reproduce. For a gear issue, include the item name or ID. Remove character names and other private details from screenshots. Do not post your save or backup file.
