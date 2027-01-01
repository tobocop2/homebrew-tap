# tobocop2/tap

One Homebrew tap for all tobocop2 packages.

## Packages

| Package | What it is | Platforms |
|---|---|---|
| [beehest](https://github.com/tobocop2/beehest) | Runs coding agents through a workflow file that you write | macOS |
| [lilbee](https://github.com/tobocop2/lilbee) | The whole local AI stack in one executable: a model manager and a search engine you can talk to | macOS, Linux x86_64 |

## Install beehest

```sh
brew install --cask tobocop2/tap/beehest
```

## Install lilbee

```sh
brew install tobocop2/tap/lilbee
```

This build fits most computers, and it works with NVIDIA and AMD cards. On Linux x86_64, these builds fit other hardware:

| Hardware | Command |
|---|---|
| NVIDIA card (CUDA) | `brew install tobocop2/tap/lilbee-cuda` |
| AMD card (ROCm) | `brew install tobocop2/tap/lilbee-rocm` |
| CPU without AVX2 (most from before 2013) | `brew install tobocop2/tap/lilbee-compat` |
| CPU without AVX2, with an NVIDIA card | `brew install tobocop2/tap/lilbee-compat-cuda` |

Each build installs the same `lilbee` command, so install one at a time. To change builds, run `brew uninstall` on the old one first. The [lilbee install guide](https://github.com/tobocop2/lilbee/blob/main/docs/install.md) has the driver versions and the other install channels.

## Update

```sh
brew update
brew upgrade --cask beehest
brew upgrade lilbee
```

For another lilbee build, use its name in the last command. Each beehest release and each final lilbee release updates this tap. Release candidates of lilbee are not published here.

## Move from the old lilbee tap

lilbee was in `tobocop2/lilbee` before. That tap is retired. If you installed lilbee from it, install it again from here:

```sh
brew uninstall lilbee
brew untap tobocop2/lilbee
brew install tobocop2/tap/lilbee
```

Your documents, models and settings stay.
