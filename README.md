# Homebrew tap for Knoll

[Knoll](https://github.com/mburakdonmez/knoll) runs isolated Linux desktops and shells, called dens, for people and AI agents.

This tap downloads Knoll through the GitHub API with a token. Homebrew needs a GitHub token that can read the Knoll repository, and git must be able to sign in to GitHub to clone this tap (for example after `gh auth setup-git`).

```sh
export HOMEBREW_GITHUB_API_TOKEN=<GitHub token>   # for example $(gh auth token)
```

| Command | Installs |
|---|---|
| `brew tap mburakdonmez/knoll` | This tap |
| `brew install --formula mburakdonmez/knoll/knoll` | The `knoll` CLI and server (macOS, Linux) |
| `brew install --cask mburakdonmez/knoll/knoll` | The Knoll desktop app (macOS) |

`brew uninstall` keeps your data in `~/.knoll`. `brew uninstall --zap --cask knoll` also deletes it.

The files come from `packaging/homebrew/generate.sh` in the Knoll repository. Do not edit them here. They are under the Apache License 2.0, the same as Knoll: see [LICENSE](LICENSE).
