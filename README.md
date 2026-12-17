# Homebrew tap for Knoll

[Knoll](https://github.com/mburakdonmez/knoll) runs isolated Linux desktops and shells, called dens, for people and AI agents.

| Command | Installs |
|---|---|
| `brew tap mburakdonmez/knoll` | This tap |
| `brew trust mburakdonmez/knoll` | Once: Homebrew asks you to trust a third-party tap |
| `brew install --formula mburakdonmez/knoll/knoll` | The `knoll` CLI and server (macOS, Linux) |
| `brew install --cask mburakdonmez/knoll/knoll` | The Knoll desktop app (macOS) |

`brew uninstall` keeps your data in `~/.knoll`. `brew uninstall --zap --cask knoll` also deletes it.

The files come from `packaging/homebrew/generate.sh` in the Knoll repository. Do not edit them here. They are under the Apache License 2.0, the same as Knoll: see [LICENSE](LICENSE).
