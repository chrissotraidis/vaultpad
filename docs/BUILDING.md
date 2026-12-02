# Building VaultPad

These are the developer build steps. Players can install the published IPA as
described in the [README](../README.md#install-on-an-ipad).

## Requirements

- Apple-silicon Mac
- Xcode with the iOS platform installed
- CMake 3.25 or newer (`brew install cmake` if you use Homebrew)
- Git
- iPad running iPadOS 15 or newer
- Apple account added in **Xcode → Settings → Apple Accounts**
- Data from a legally purchased copy of Fallout 2

## 1. Clone and prepare

```bash
git clone --recursive https://github.com/chrissotraidis/vaultpad.git
cd vaultpad
./scripts/setup.sh
```

`setup.sh` checks the toolchain, initializes the engine submodule, creates your ignored local signing file, and generates the Simulator project. The first configure may download the engine's pinned open-source dependencies.

## 2. Add your development team

Open `ios/Config/Signing.xcconfig` and replace `YOURTEAMID` with the team ID shown by your Apple developer account:

```xcconfig
DEVELOPMENT_TEAM = YOURTEAMID
CODE_SIGN_STYLE = Automatic
```

If the default bundle identifier (`com.chrissotraidis.vaultpad`) is already registered to another team, choose a unique identifier for your private build in `ios/Config/VaultPad.xcconfig`, for example:

```xcconfig
PRODUCT_BUNDLE_IDENTIFIER = com.yourname.vaultpad
```

## 3. Generate the device build

```bash
./scripts/build-device.sh Debug
open out/build/engine-ios-device/fallout2-ce.xcodeproj
```

In Xcode:

1. Select the `fallout2-ce` target.
2. Open **Signing & Capabilities**, enable automatic signing, and select your team.
3. Connect and trust your iPad, then choose it as the run destination.
4. Press **Run**.
5. If iPadOS asks, enable **Developer Mode** under **Settings → Privacy & Security**, restart the iPad, and run again.

Xcode registers the device and creates a development provisioning profile when automatic signing is available. Apple maintains the current device steps in [Running your app on simulated or physical devices](https://developer.apple.com/documentation/xcode/running-your-app-on-simulated-or-physical-devices) and [Enabling Developer Mode on a device](https://developer.apple.com/documentation/xcode/enabling-developer-mode-on-a-device).

## 4. Import your game

On first launch, tap **Select Game Folder** and choose the folder containing `master.dat` and `critter.dat`. `patch000.dat` and a `data` folder are imported when present. VaultPad validates the selection, copies the data into its private Documents container, and launches the game.

Installing a new development build over the existing app preserves the container when the bundle identifier stays the same. Deleting the app deletes its container, including imported game data and saves.

## Run in the iPad Simulator

The Simulator is the fastest path for development and UI review. It still needs your local game data.

```bash
git clone --recursive https://github.com/chrissotraidis/vaultpad.git
cd vaultpad
./scripts/setup.sh
xcrun simctl list devices available
./scripts/build-simulator.sh Debug
./scripts/install-simulator.sh YOUR-IPAD-SIMULATOR-UDID
```

`Release` also works in place of `Debug`. VaultPad launches automatically. Use the first-run folder picker to import your data, or pass a local data folder as the second install-script argument during development:

```bash
./scripts/install-simulator.sh YOUR-IPAD-SIMULATOR-UDID /absolute/path/to/your/fallout2-data
```

The import folder must contain `master.dat` and `critter.dat`. Import happens locally inside the Simulator container. `ref/`, build output, signing configuration, game data, saves, and IPA files are excluded from Git.

## Build a release artifact

Create an unsigned arm64 app and IPA:

```bash
./scripts/package-release.sh 0.1.1-preview.4 Release
```

Artifacts are written under `out/release/` with a sibling SHA-256 file:

```bash
cd out/release
shasum -a 256 -c VaultPad-0.1.1-preview.4-unsigned.ipa.sha256
```

The IPA is intentionally unsigned. Install it with a signing/sideloading tool that uses your Apple account, or sign and run the generated device project in Xcode. VaultPad does not ship credentials, certificates, provisioning profiles, or a signing service.

## Repository safety

The release verifier rejects proprietary DAT files, saves, `ref/`, AppleDouble metadata, and accidental game content. Run the repository safety checks at any time:

```bash
./scripts/verify-repository.sh
```

The repository layout, required checks and contribution rules are in [DEVELOPMENT.md](DEVELOPMENT.md).
