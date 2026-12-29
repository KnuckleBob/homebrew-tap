# KnuckleBob's Homebrew tap

| Formula | What it is |
|---|---|
| `nwp500-monitor` | Logs a Navien NWP500 water heater and shows its charts in your web browser. See the [project page](https://github.com/KnuckleBob/nwp500-monitor). |

Needs macOS 26 or 27.

## Install

```bash
brew install KnuckleBob/tap/nwp500-monitor
```

```bash
nwp500 setup
```

## Upgrade

```bash
brew update
```

```bash
brew upgrade nwp500-monitor
```

## Remove

Stop the background jobs first:

```bash
nwp500 uninstall
```

```bash
brew uninstall nwp500-monitor
```

Your readings, login and settings are kept. See [Remove](https://github.com/KnuckleBob/nwp500-monitor/blob/main/docs/upgrade-and-remove.md#remove) for how to delete them too.
