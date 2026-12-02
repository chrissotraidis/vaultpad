# What VaultPad adds

Fallout 2 Community Edition makes the game portable. VaultPad makes it playable by touch. Instead of asking every finger movement to impersonate a mouse, VaultPad turns the actions you need into clear, persistent choices.

- **Tap what you mean.** Tap the ground to walk or run, a door to use it, a dialogue response to choose it, or an enemy to attack.
- **Pan without losing your action.** Two-finger drag moves the map only while both fingers are down, then returns you to the selected action.
- **Read combat at a glance.** The dock names the current attack, its action-point cost, the alternate action, and End Turn.
- **Keep Fallout's interface intact.** Full HUD preserves the original 4:3 presentation and adds controls only where touch needs help.
- **Choose your control style.** Hybrid is touch-first, Direct puts every tap under your finger, and Trackpad remains available for precision screens.
- **Protect your progress.** Background quicksave, foreground audio recovery, and save import/export are built into the iPad shell.

## Features

| Experience | What VaultPad adds |
| --- | --- |
| Direct gameplay | Tap-to-move, tap-to-use, direct dialogue choices, and finger-sized targets for inventory, barter, character creation, and save/load |
| Control model | Touch-first Hybrid, fully direct taps, optional Trackpad precision, persistent sensitivity, and multi-finger shortcuts |
| Combat | Compact Walk / Run / Use / Attack dock with current action cost, alternate action preview, and explicit End Turn guidance |
| Map navigation | Momentary two-finger panning that releases cleanly back to the selected gameplay action |
| Display | **Full HUD** for the original 640×480 interface or **More Map** for extra scene area |
| First launch | Native Files folder picker, required-file validation, import progress, and recoverable errors |
| iPad lifecycle | Background quicksave, safe pause/resume, audio-session recovery, and touch-state reset |
| Saves | Local save archive export and validated `SAVEGAME` folder import |
| Product layer | Original VaultPad onboarding, icon, Field Terminal, legal notices, and iPad-only configuration |
| Builds | Reproducible Apple-silicon Simulator build and unsigned arm64 iPad build |

## Screenshots

<p align="center">
  <img src="images/vaultpad-gameplay.jpg" alt="Fallout 2 gameplay in VaultPad with the compact touch dock" width="92%">
</p>

<p align="center">
  <sub><b>Tap the world directly.</b> Walk or Run, Use, action cost, alternate action, and VaultPad settings stay close to Fallout's original HUD.</sub>
</p>

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="images/vaultpad-bring-your-own-game.jpg" alt="VaultPad's local game-data importer running on an iPad Pro simulator">
      <br><sub><b>Native first launch.</b> Select your local Fallout 2 folder in Files. VaultPad validates it and keeps the imported data on the iPad.</sub>
    </td>
    <td width="50%" valign="top">
      <img src="images/vaultpad-field-terminal.png" alt="VaultPad Field Terminal settings for touch controls, display, and save backup">
      <br><sub><b>One native field terminal.</b> Configure controls, display scale, dock visibility, and local save backups without editing configuration files.</sub>
    </td>
  </tr>
</table>

## Your game stays yours

- No game content is tracked in this repository or packaged in release artifacts.
- First-run import copies files locally into VaultPad's private app container.
- Save export creates a standard ZIP containing save slots only.
- The release verifier rejects proprietary DAT files, saves, `ref/`, AppleDouble metadata, and accidental game content.
- No account, telemetry service, game downloader, or upload path exists.
