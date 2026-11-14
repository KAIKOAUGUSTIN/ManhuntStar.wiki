# 💾 Files and Updating

## The data folder

Paper: `plugins/ManhuntStar/` · Fabric and NeoForge: `config/manhuntstar/`

| File | What it is | Edit it? |
|---|---|---|
| `config.yml` | Every option, commented. See [Configuration](Configuration). | Yes (then `/manhunt reload`), or in game. |
| `lang/*.yml` | The texts of each language. See [Languages](Languages). | Yes. |
| `lang/old/` | Copies of language files from before an update. | Backups. |
| `old/` | Copies of `config.yml` from before an update (`config-v<version>.yml`). | Backups. |
| `skins/` | Your own skin `.png` and `cache.yml`, the skin cache. See [Skins](Skins). | Add `.png` files. |
| `bots.yml` | The saved bots, groups, rings, the hunt in progress and the pause. | No: use the commands. |
| `config-old.yml`, `messages-old.yml` | Left by a migration from 1.5.x or older. | Can be deleted. |

FastStats has its own shared file, `faststats/config.properties` (in `plugins/` on Paper, `config/` on the mods). See [Statistics and Error Reports](Statistics-and-Error-Reports).

## Updating ManhuntStar

1. Stop the server.
2. Replace the old jar with the new one (on the mods, pick the jar for your Minecraft version).
3. Start the server.

`config.yml`, the language files and `bots.yml` have a **version**. When a new ManhuntStar changes one of them, it is updated on the first start:

- **`config.yml`**: rewritten from the new default file, so new options come **with their comments**; renamed options are moved; **your values are kept**. The previous file goes to `old/config-v<version>.yml`.
- **Language files**: new texts are added, renamed ones moved, and **your edited texts are kept** (except a text whose default changed a lot). The previous file goes to `lang/old/<language>-v<version>.yml`.
- **`bots.yml`**: read in its own version, so a future format change can update older files.

Every file is written to a temporary file first and then swapped in, so a crash or a full disk never leaves a half-written file: the next start simply tries again.

A file with a **YAML error** (a typo, a bad indentation) is never rewritten, neither by the update nor by changes in game: ManhuntStar logs a warning, uses the defaults for what it can't read, and leaves the file for you to fix. Fix it and restart.

Don't change `config-version` in `config.yml` or `version` in the language files.

## Upgrading from 1.5.x or older

Versions up to 1.5 had a Portuguese `config.yml` and a `messages.yml`. On the first start of a newer version:

- the old `config.yml` is **converted** to the new English keys, keeping your values (old values such as `sim`/`nao`, `facil`, `protegido` are translated), with the language set to `pt-br`; the original is saved as `config-old.yml`;
- `messages.yml` is renamed to `messages-old.yml`: texts now live in the language files. Copy any custom text you had into `lang/pt-br.yml`.

If bStats was off for every plugin (`enabled: false` in `plugins/bStats/config.yml`), the converted file has the FastStats options off too.

## Upgrading from 1.6.x (bStats) to 2.x (FastStats)

2.0 replaced bStats with FastStats. Your bStats choice is kept: if bStats was off for every plugin, both `faststats.statistics` and `faststats.error-reports` start off when `config.yml` gets the `faststats` section. After that they are yours to change.
