# VaultPad

<p align="center">
  <img src="ios/Assets.xcassets/AppIcon.appiconset/AppIcon-v2.png" width="128" height="128" alt="VaultPad app icon">
</p>

<p align="center">
  <img alt="iPadOS 15+" src="https://img.shields.io/badge/iPadOS-15%2B-0A84FF?logo=apple">
  <img alt="Fallout 2 Community Edition engine" src="https://img.shields.io/badge/engine-Fallout%202%20Community%20Edition-8B5A2B">
  <img alt="Developer preview" src="https://img.shields.io/badge/status-developer%20preview-FFD60A">
  <img alt="Game data not included" src="https://img.shields.io/badge/game%20data-not%20included-FF453A">
  <a href="https://github.com/chrissotraidis/padmint"><img alt="VaultPad setup in PadMint" src="https://img.shields.io/badge/PadMint-guided%20setup-3EB489"></a>
  <a href="https://discord.gg/xwHfUD2bxW"><img alt="Join the VaultPad Discord" src="https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&amp;logoColor=white"></a>
</p>

**Fallout 2 on iPad with direct touch controls, built on Fallout 2 Community Edition.**
VaultPad turns the actions you need into clear, persistent choices. Tap the
ground to walk or run, a door to use it, a dialogue response to choose it or an
enemy to attack. Two-finger drag pans the map and then returns you to the
selected action. In combat, the dock names the current attack, its action-point
cost, the alternate action and End Turn. Fallout's original interface stays
intact, and background quicksave, save import and export and native settings
are built into the iPad app.

VaultPad runs on [Fallout 2 Community Edition](https://github.com/fallout2-ce/fallout2-ce),
the open-source engine that makes the game portable. VaultPad adds the touch
layer, an iPad-scale HUD, native onboarding, the Field Terminal settings screen
and lifecycle handling. See [what VaultPad adds](docs/FEATURES.md).

> [!IMPORTANT]
> VaultPad does **not** include Fallout 2 or any Bethesda, ZeniMax, or Microsoft
> assets. You need data from a legally purchased copy. Import happens locally.
> VaultPad does not download or upload your game files.

> [!NOTE]
> **AI disclosure:** VaultPad uses substantial AI assistance for code, tests,
> documentation, debugging and maintenance. Some support replies and maintenance
> tasks are automated. There is no audited percentage of AI-generated code.
> Build, test and device records describe what was checked. This disclosure
> concerns VaultPad's workflow, not the authorship of its upstream projects.

<p align="center">
  <img src="docs/images/vaultpad-gameplay.jpg" alt="Fallout 2 gameplay in VaultPad with the compact touch dock" width="92%">
</p>

<a id="install-on-an-ipad"></a>
## Get VaultPad

The IPA on the [releases page](https://github.com/chrissotraidis/vaultpad/releases)
contains no game data, so no build is needed. You add your own game files in the
app. [PadMint](https://github.com/chrissotraidis/padmint) lists VaultPad with the
same steps.

You need an iPad on iPadOS 15 or newer and the data from your own legally
purchased copy of Fallout 2.

1. Download `VaultPad-0.1.1-preview.4-unsigned.ipa` from
   [0.1.1 Preview 4](https://github.com/chrissotraidis/vaultpad/releases/tag/v0.1.1-preview.4)
   and check it against its `.sha256` file.
2. Install it with AltStore Classic, SideStore or Sideloadly, signed with your
   own Apple ID.
3. Open VaultPad, tap **Select Game Folder** and choose the folder that contains:

```text
master.dat       required
critter.dat      required
patch000.dat     optional
data/            optional
```

VaultPad checks the folder, copies the data into its private Documents
container and launches the game. Nothing is sent off the iPad. Every input is
staged and checked before it replaces installed data. Missing or incomplete
files report an error, and empty required files return to setup. If importing
fails, keep the original folder, download any cloud files locally and choose it
again.

**Updating:** install over the existing app with the same signing account and
bundle identifier to keep your saves.

> [!WARNING]
> Deleting VaultPad also deletes its app container, including imported game data
> and saves. Export saves from the Field Terminal before uninstalling.

To build VaultPad yourself, see the [build instructions](docs/BUILDING.md). The
[installation guide](docs/INSTALL.md) covers checksums, saves and the current
test boundary.

## Current status

**Developer preview.** VaultPad **0.1.1 Preview 4** (build 6) is the current
release. It shows the game the right way up and full screen when iPadOS puts it
on a TV or monitor as an extended display, with the trackpad cursor following
the pointer there. It also answers `padmint-vaultpad://`, so **Play** in
PadMint's iPhone and iPad library opens it. A build of this release was
installed in place on an iPad Pro (iPadOS 27.2.1) on 26 November 2026, opened
from PadMint over a TV and played.

The app has run in 11-inch and 13-inch iPad Pro Simulators and on a physical
12.9-inch iPad Pro (6th generation). Onboarding, direct touch, movement,
inventory, dialogue, barter, combat, world-map travel, settings return,
lifecycle saves and in-place device updates have been tested through the real
game UI.

Remaining work covers touch comfort over longer sessions, hardware keyboard and
mouse behavior, broader iPad coverage, and interruption and thermal testing.
TestFlight and App Store availability are not claimed. See
[testing and acceptance](docs/TESTING.md) and the
[documentation index](docs/README.md).

## Frequently asked questions

<details>
<summary><strong>Does VaultPad include the game?</strong></summary>

No. VaultPad contains the engine source, the native iPad layer and original app
artwork. Select data from a legally purchased copy on first launch. The import
stays on the device.

</details>

<details>
<summary><strong>Which iPads are supported?</strong></summary>

The app targets iPadOS 15 or newer and iPad only. Simulator coverage includes
11-inch and 13-inch iPad Pro profiles, and signed builds have been installed and
played on a 12.9-inch iPad Pro (6th generation). Broader device coverage,
battery, thermals, hardware pointers and long-session interruption handling are
not yet certified.

</details>

<details>
<summary><strong>How do the touch controls work?</strong></summary>

VaultPad starts in **Hybrid** mode, with direct taps for play and momentary
two-finger map panning. **Direct** puts every tap under your finger, and
**Trackpad** stays available for precision screens.

| Input | Result |
| --- | --- |
| One-finger tap | Walk or run, choose, interact, attack, or activate the control under your finger |
| Two-finger drag | Pan the map while both fingers remain down. Lifting restores the selected command |
| Three-finger swipe down | Back / Escape |
| Three-finger hold | Highlight nearby interactive objects |
| Four-finger hold | Quicksave |

The dock above the HUD holds Walk / Run, Use, Attack, the current action,
Switch to, End Turn in combat, and the gear-and-VP badge that opens the Field
Terminal. See [touch controls](docs/CONTROLS.md) for inventory, barter,
character creation and display presets.

</details>

<details>
<summary><strong>I hid the VaultPad dock. How do I get it back?</strong></summary>

Tap the gear-and-VP badge above the HUD, choose **Full Dock** under **VaultPad
Dock**, then choose **Apply & Return**.

</details>

<details>
<summary><strong>Where are saves stored, and how do I protect them?</strong></summary>

Inside VaultPad's Documents container under `data/SAVEGAME/`. App updates
preserve the container, and deleting the app deletes it.

Before deleting the app, open the Field Terminal → **Export Saves…** → **Save
to Files**. VaultPad creates a standard ZIP. After reinstalling and importing
the game data, expand the ZIP in Files, start the game, open the Field Terminal →
**Import Save Folder…** and select the expanded folder.

</details>

<details>
<summary><strong>Can I use mods?</strong></summary>

Vanilla Fallout 2, Unofficial Patch-class updates and compatible language packs
are the supported first-release boundary. Restoration Project Updated is
experimental. Total conversions or mods that need unsupported sfall behavior are
not promised. See [mod compatibility](docs/MODS.md).

</details>

<details>
<summary><strong>Does VaultPad send anything off my iPad?</strong></summary>

No. There is no account, telemetry service, game downloader or upload path.
First-run import copies files into VaultPad's private app container, and save
export creates a ZIP containing save slots only. No game content is tracked in
this repository or packaged in releases.

</details>

<details>
<summary><strong>Where are the other answers?</strong></summary>

The [full FAQ](docs/FAQ.md) covers the same topics in a single page.

</details>

## Report a problem

[Open an issue](https://github.com/chrissotraidis/vaultpad/issues) with:

- iPad model and iPadOS version
- touch mode and display preset
- exact screen or game state
- steps to reproduce
- screenshot or short recording when the issue is visual
- whether the same behavior reproduces in the Simulator

For a mod issue, include the exact mod version and installation layout. Never
attach or commit game data, save files, signed IPAs, provisioning profiles or
Apple credentials.

## Build and contribute

Development uses an Apple Silicon Mac with Xcode and its iOS platform, CMake
3.25 or newer and Git. The engine is a submodule pinned to this repository's
`engine-vaultpad` branch. Before opening a pull request:

```bash
./scripts/verify-repository.sh
./scripts/build-simulator.sh Debug
```

[Build instructions](docs/BUILDING.md) · [Development workflow](docs/DEVELOPMENT.md) ·
[Testing and acceptance](docs/TESTING.md) · [Documentation index](docs/README.md)

## Community and support

[Join the Discord](https://discord.gg/xwHfUD2bxW) for help and news. It is one
community for VaultPad and its sibling projects, such as KartPad, BlueWake and
MeleePad. Ask about setup and installing, share how it runs on your device, and
hear about new releases first.

Found a bug? [Open an issue](https://github.com/chrissotraidis/vaultpad/issues)
with your device, its OS version and the steps that led to it.

## License

VaultPad is built on [Fallout 2 Community Edition](https://github.com/fallout2-ce/fallout2-ce).
The engine and VaultPad's modifications are distributed under the included
[Sustainable Use License](LICENSE.md). Dependency notices are in
[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Legal

VaultPad is unofficial, free, and non-commercial. It is not affiliated with,
endorsed, or sponsored by Bethesda Softworks, ZeniMax Media, or Microsoft.
Fallout is a registered trademark of ZeniMax Media Inc. No game content is
included. This README is not legal advice.
