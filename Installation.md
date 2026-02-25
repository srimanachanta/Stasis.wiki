# Installation

Stasis is an unsigned application, so macOS requires you to explicitly authorize it before it can be opened.

## Homebrew (Recommended)

The easiest way to install. The `--no-quarantine` flag automatically bypasses the Gatekeeper security warning:

```bash
brew install --cask --no-quarantine srimanachanta/tap/stasis
```

## Direct Download

1. Download the latest `.dmg` from [[GitHub Releases](https://github.com/srimanachanta/Stasis/releases)](https://github.com/srimanachanta/Stasis/releases).
2. Open the `.dmg` and drag Stasis into your `/Applications` folder.
3. Open Terminal and remove the Apple quarantine restriction:
   ```bash
   xattr -cr /Applications/Stasis.app
   ```
4. Open Stasis from your Applications folder.

> **Why is this needed?** Apple quarantines apps downloaded from the internet that aren't signed with a paid developer certificate. The `xattr` command tells macOS you trust the app. This is a one-time step.