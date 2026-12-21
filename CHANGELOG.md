# Gear Checklist 1.4

[Download Setup for Windows x64](https://github.com/zuhstyy/Gear-Checklist/releases/download/v1.4/Gear-Checklist-1.4-Setup.exe)

## Import a Forever character

1. If you use ONEFORALL, log out of WoW Forever or type `/reload` to save the latest snapshot.
2. Open Gear Checklist and select a character in the prompt or under **Import & backup**. Review the suggested build and choose a new or existing profile.
3. Choose **Import character** or **Update profile**. Equipped items and bags are included by default. Bank snapshots are optional and can be stale.

Linked profiles add newly recognized items after the game writes a newer snapshot. The app checks local saves once a minute while open. Existing checks are retained. Use **Stop syncing** to unlink a character. Profiles and source files stay on your PC. Automatic detection reads account-wide `OneForAll.lua` files under common local WoW Forever installation folders. If needed, choose your file manually.

Without ONEFORALL, open **Import without ONEFORALL**. Run the supplied command in game and paste the result into the app. Select your build and confirm. This one-time fallback has been tested with simulated WoW APIs.

**Updating from 1.3** — Choose **Updates → Check now** and wait for the prompt. Choose **Install now**, then reopen from Start after Setup finishes. Versions 1.1 and 1.2 install a verified update on exit with automatic updates enabled. Version 1.0 needs Setup once.

The Windows installer does not have a trusted publisher certificate. Windows may warn or block installation. Keep Windows security enabled. Only the installer is needed for a new installation.
