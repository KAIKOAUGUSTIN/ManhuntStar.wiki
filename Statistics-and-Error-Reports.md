# 📊 Statistics and Error Reports

ManhuntStar uses [FastStats](https://faststats.dev) for anonymous statistics and for reports of its own errors. They help to see which versions are in use and to find bugs nobody reported.

Where it runs: on **Paper** and on the mods' **dedicated servers**. Singleplayer and LAN worlds send nothing. Jars you build yourself (with no FastStats project token) send nothing either.

## 📈 Anonymous statistics

Option: `faststats.statistics` (key `statistics`, on by default).

What is sent:

- that a server runs ManhuntStar (the server count);
- the Minecraft, loader (Paper, Fabric, NeoForge) and Java versions;
- the number of bots;
- the language (`general.language`);
- the default difficulty (`bots.default-difficulty`).

## 🐞 Error reports

Option: `faststats.error-reports` (key `errorreports`, on by default).

What is sent: **ManhuntStar's own errors**, meaning the exception type, the message and the stack trace, together with the statistics (every 30 minutes and when the server stops). FastStats removes IP addresses, the system user name and a few kinds of secrets from the messages.

Only errors that go through ManhuntStar's code are reported, never other plugins' or mods' errors. Errors reading YAML files (a typo in your own `config.yml`) are not reported either.

## First run

When FastStats runs for the first time on a server (no `faststats/config.properties` yet, from any plugin or mod), it creates the file and **nothing is sent until the next restart**. That gives the owner a chance to turn it off first.

## Turning it off

| To turn off... | Do this | When it applies |
|---|---|---|
| ManhuntStar's statistics | `faststats.statistics: false` | Next restart |
| ManhuntStar's error reports | `faststats.error-reports: false` | Next restart |
| Every plugin's and mod's FastStats | `enabled=false` in `faststats/config.properties` | Next restart |
| Every plugin's and mod's error reports | `submitErrors=false` in `faststats/config.properties` | Next restart |

`faststats/config.properties` is in `plugins/` on Paper and in `config/` on the mods.

Both ManhuntStar options can also be changed with `/manhunt settings` or in the [Menu](Menu) (Settings → General), but like in the file they only take effect on the next restart.

## bStats (up to 1.6)

Up to 1.6.x the Paper plugin used bStats. If you had turned bStats off for every plugin (`enabled: false` in `plugins/bStats/config.yml`), both FastStats options **start off** when you update. See [Files and Updating](Files-and-Updating#upgrading-from-16x-bstats-to-2x-faststats).

## Other network use

Besides FastStats, ManhuntStar only connects to:

| Host | Why | Option |
|---|---|---|
| `api.github.com` | Update check, at start and every 6 hours | `general.update-check` |
| `api.mojang.com`, `sessionserver.mojang.com` | Bot skins | — |
| `api.mineskin.org` | Signing the fallback skin, once | `general.mineskin-fallback-skin` |
