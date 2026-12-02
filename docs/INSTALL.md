# Install VaultPad

> [!IMPORTANT]
> **Unsigned preview available.** You can download the existing IPA below;
> building from source is optional. You still need to sign it for your own iPad.

VaultPad is an iPadOS developer preview. The downloadable IPA is unsigned and requires your own Apple account and signing/sideloading tool. You also need data from a legally purchased copy of Fallout 2. The repository and release artifact contain no game data.

## Download the unsigned IPA

Download `VaultPad-<version>-unsigned.ipa` and its checksum from the [latest release](https://github.com/chrissotraidis/vaultpad/releases), currently [0.1.1 Preview 4](https://github.com/chrissotraidis/vaultpad/releases/tag/v0.1.1-preview.4). Verify the download, then install it with a signing/sideloading tool that uses your Apple account:

```bash
shasum -a 256 -c VaultPad-0.1.1-preview.4-unsigned.ipa.sha256
```

VaultPad does not supply credentials, certificates, provisioning profiles, or a signing service.

## Build from source

Building VaultPad requires macOS, Xcode, CMake 3.25 or newer, Git, and an Apple account. The Simulator, unsigned device artifact, and Xcode signing steps are in [BUILDING.md](BUILDING.md).

## Game data and saves

- Game data is copied into VaultPad's private Documents container and is never uploaded.
- Deleting the app deletes its container. Export saves from VaultPad Settings before uninstalling a device build.
- Reinstalling over an existing build preserves the container.
- The app's Settings screen can export saves as a ZIP and import validated `SAVEGAME/SLOTxx` folders.

## Current test boundary

Simulator builds have run on 11-inch and 13-inch iPad Pro profiles. Signed development builds have also been installed, updated in place, launched, and played on a physical 12.9-inch iPad Pro (6th generation). Hardware keyboard/mouse behavior, broad device coverage, battery and thermal behavior, TestFlight, and App Store installation are not certified. See [TESTING.md](TESTING.md).
