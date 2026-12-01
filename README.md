# Homebrew tap for 404ME

[404ME – Person not found](https://github.com/DamienDrash/404me): free, local software that asks data brokers to delete your personal data under the GDPR. Stage: alpha. The letters are not legal advice.

```bash
brew tap damiendrash/tap
brew install --cask 404me        # desktop app (macOS, notarized)
brew install four04me            # command line and MCP server (macOS, Linux)
```

Homebrew formula names cannot start with a digit, so the command line formula is called `four04me`; the program it installs is `404me`. If Homebrew asks you to trust the tap, run `brew trust damiendrash/tap`.

The files here are generated per release by [`scripts/packaging/generate.py`](https://github.com/DamienDrash/404me/blob/main/scripts/packaging/generate.py) and tested in the 404ME repository before they are copied here. Please open issues in the [404ME repository](https://github.com/DamienDrash/404me/issues).
