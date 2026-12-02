# Homebrew tap of DamienDrash

Apps: [404ME](#404me), [Ferris IDEA](#ferris-idea) and [Sayglyph](#sayglyph).

## 404ME

[404ME – Person not found](https://github.com/DamienDrash/404me): free, local software that asks data brokers to delete your personal data under the GDPR. Stage: alpha. The letters are not legal advice.

```bash
brew tap damiendrash/tap
brew install --cask 404me        # desktop app (macOS, notarized)
brew install four04me            # command line and MCP server (macOS, Linux)
```

Homebrew formula names cannot start with a digit, so the command line formula is called `four04me`; the program it installs is `404me`. If Homebrew asks you to trust the tap, run `brew trust damiendrash/tap`.

The files here are generated per release by [`scripts/packaging/generate.py`](https://github.com/DamienDrash/404me/blob/main/scripts/packaging/generate.py) and tested in the 404ME repository before they are copied here. Please open issues in the [404ME repository](https://github.com/DamienDrash/404me/issues).

## Ferris IDEA

[Ferris IDEA](https://github.com/DamienDrash/ferris-idea): a Rust-native IDE for code and databases whose operations are MCP tools for AI agents. The cask installs the signed and notarized app for macOS on Apple Silicon and links the `ferris-idea` command.

```bash
brew install --cask damiendrash/tap/ferris-idea
```

The cask is generated per release by [`scripts/packaging/generate.py`](https://github.com/DamienDrash/ferris-idea/blob/main/scripts/packaging/generate.py) from the release's checksums and checked by the Packages workflow of the Ferris IDEA repository before it is copied here. Please open issues in the [Ferris IDEA repository](https://github.com/DamienDrash/ferris-idea/issues).

## Sayglyph

[Sayglyph](https://github.com/DamienDrash/sayglyph): free, local dictation – hold fn, speak, release, and clean text appears in any app. Whisper and a local language model run on your Mac. The cask installs the signed and notarized app for macOS on Apple Silicon and links the `sayglyph` command (including the MCP server).

```bash
brew install --cask damiendrash/tap/sayglyph
```

The cask is generated per release by [`scripts/packaging/generate.py`](https://github.com/DamienDrash/sayglyph/blob/main/scripts/packaging/generate.py) from the release's checksums and checked by the Packages workflow of the Sayglyph repository before it is copied here. Please open issues in the [Sayglyph repository](https://github.com/DamienDrash/sayglyph/issues).
