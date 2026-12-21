# Gear Checklist 1.1

[Download Gear-Checklist-1.1-Setup.exe](https://github.com/zuhstyy/Gear-Checklist/releases/download/v1.1/Gear-Checklist-1.1-Setup.exe) for Windows 10 or 11 x64. Close the previous copy first. Run Setup once, then use the new Start menu shortcut. Version 1.0 cannot update itself. Your existing profiles stay on this PC.

- Setup installs for the current Windows user, creates a Start menu shortcut and offers a desktop shortcut. It checks for .NET Framework 4.8 and installs WebView2 if missing and online.
- **Compare tiers** shows and prints the active spec’s Pre-Raid and T1 picks together.
- **Updates** checks WOWTBC.GG for your selected build. Lists are cached for offline use. Change specs to refresh a different build. Choose **Check now** for an immediate check.
- Automatic checks run on startup and every six hours while open. A verified newer app installs on exit. Clear **Automatic updates** to pause both background checks and installation.
- Gear Checklist verifies a signed update manifest and the SHA-256 of the installer. The installer itself does not have a trusted Windows publisher signature. Windows may warn or block installation. Keep Windows security enabled.

Only Setup is needed. Gear-Checklist-update.txt is for the app. GitHub’s source archives contain documentation.
