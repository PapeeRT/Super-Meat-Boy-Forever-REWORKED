# GitHub Releases update flow

Repository: `PapeeRT/Super-Meat-Boy-Forever-REWORKED`

Latest release endpoint:
`https://api.github.com/repos/PapeeRT/Super-Meat-Boy-Forever-REWORKED/releases/latest`

## Release conventions

- Use semantic version tags such as `v0.1.0`.
- Attach a Windows x64 launcher package to each stable release.
- Include user-facing changes in the release description.
- Publish a SHA-256 checksum for each downloadable package.
- Do not publish game binaries, proprietary game assets, or credentials.

## Client behavior

1. Query the latest-release endpoint with a descriptive User-Agent.
2. Compare the returned tag with the installed launcher version.
3. Show the release name, version, and release notes.
4. Require user approval.
5. Download the selected asset to a temporary directory.
6. Verify its SHA-256 against the published checksum.
7. Close the launcher and use a separate updater helper to replace it; never replace a running executable in place.
8. Keep a recoverable previous launcher until the new version starts successfully.

A repository without a published release asset does not yet provide an update for the launcher.
