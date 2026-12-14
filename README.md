# SUPER MEAT BOY FOREVER: REWORKED

**FOREVER MEANS FOREVER.**

An unofficial community launcher and modding project for Super Meat Boy Forever. REWORKED keeps its own configuration and mod files separate from the game's installation so game verification or reinstalling does not erase user settings.

## Project status

The existing launcher foundation supports selecting and launching a user's installed game executable. Runtime mod loading, in-game features, and the self-updater are works in progress; do not assume they are functional until a tested release says so.

## Planned features

- Launcher styled after Super Meat Boy Forever.
- GitHub Releases update checks and user-approved updates.
- External REWORKED data/configuration directory.
- Transparent, version-checked mod-loader integration.
- Future game-specific features: fly, noclip, manual original-style movement, REWORKED notification/logo, character support, and optional 2010 soundtrack replacement.

## Releases and updater

Latest release endpoint:
`https://api.github.com/repos/PapeeRT/Super-Meat-Boy-Forever-REWORKED/releases/latest`

Stable releases should use semantic version tags (for example, `v0.1.0`) and attach a Windows x64 launcher package. The updater should display release notes, require user approval, verify SHA-256, and never overwrite game installation files.

## Distribution and safety

- This project does not include the game's executable or proprietary game assets.
- Users must own and install the game through Steam or Epic Games.
- Never commit credentials, access tokens, or proprietary game files.
- Mod loading should be explicit, local, and reversible.

## License

No license has been granted yet. All rights reserved unless a license is added.
