# 🔧 Configuration

Everything is in `config.yml`, commented:

- Paper: `plugins/ManhuntStar/config.yml`
- Fabric and NeoForge: `config/manhuntstar/config.yml`

Every option (except the two lists) can also be changed **in game**, right away and without a restart, with `/manhunt settings <key> <value>` or in the [Menu](Menu) (Settings). The change is written back to `config.yml`. After editing the file by hand, run `/manhunt reload`.

The **command key** of each option is in square brackets in `config.yml` and in the tables below. `/manhunt settings` lists them all with their values.

Don't change `config-version`: ManhuntStar uses it to update the file (see [Files and Updating](Files-and-Updating)).

## 🌐 general

| Path | Key | Default | Values | What it does |
|---|---|---|---|---|
| `general.language` | `language` | `en` | a file in `lang/` | Language of the messages and the menu. See [Languages](Languages). |
| `general.tab-list` | `tablist` | `true` | true/false | Bots show up in TAB as players, with skin and ping. |
| `general.join-leave-messages` | `joinmessages` | `true` | true/false | "X joined/left the game" when a bot is created or removed. |
| `general.death-messages` | `deathmessages` | `true` | true/false | Vanilla-style death messages for the bots (follows the death messages gamerule). |
| `general.count-in-server-list` | `serverlistcount` | `true` | true/false | Bots count in the online players and the names of the server list. |
| `general.include-in-list-command` | `listcommand` | `true` | true/false | `/list` includes the bots, in the vanilla format. |
| `general.respect-disabled-pvp` | `respectpvp` | `false` | true/false | With PvP off in the world, bots don't hit players. |
| `general.mineskin-fallback-skin` | `mineskin` | `true` | true/false | With no skin for the name, use the first `.png` in `skins/` (or the robot), signed once by MineSkin. See [Skins](Skins). |
| `general.update-check` | `updatecheck` | `true` | true/false | Look for a new version on GitHub at start and every 6 hours. |

## 📊 faststats

Read when the server starts: changing them takes effect on the **next restart**. See [Statistics and Error Reports](Statistics-and-Error-Reports).

| Path | Key | Default | What it does |
|---|---|---|---|
| `faststats.statistics` | `statistics` | `true` | Anonymous statistics. |
| `faststats.error-reports` | `errorreports` | `true` | ManhuntStar's own errors, sent with the statistics. |

## 🤖 bots

| Path | Key | Default | Values | What it does |
|---|---|---|---|---|
| `bots.max-health` | `bothealth` | `20` | 1–500 | Bot max health. |
| `bots.invincible` | `botinvincible` | `false` | true/false | Bots take no damage (only the void and `/kill`). |
| `bots.respawn` | `respawn` | `true` | true/false | Bots respawn 5 s after dying. |
| `bots.persistent` | `persistentbots` | `true` | true/false | Bots come back after a restart (`bots.yml`). |
| `bots.drop-inventory` | `dropinventory` | `true` | true/false | Bots drop their inventory on death. |
| `bots.gear-persistence` | `gearpersistence` | `keep_on_respawn_no_drop` | see below | What happens to the best sword, pickaxe and armor on death. |
| `bots.phase-duration-multiplier` | `phasemultiplier` | `1.0` | 0.1–5.0 | Multiplies the length of each phase. |
| `bots.default-difficulty` | `defaultdifficulty` | `terminator` | `easy`, `medium`, `hard`, `terminator` | Difficulty when the command doesn't give one. |
| `bots.auto-eat` | `autoeat` | `true` | true/false | Bots eat when hungry. |
| `bots.auto-golden-apple` | `autogapple` | `true` | true/false | Golden apples in combat (phase 5+). |
| `bots.extinguish-with-water` | `firewaterescape` | `true` | true/false | Put out fire with a water bucket (phase 3+). |
| `bots.mobs-attack-bots` | `mobsattackbots` | `true` | true/false | Hostile mobs attack the bots like players. |
| `bots.mobs-that-ignore-bots` | — | `[]` | entity types | Mobs that never target the bots, e.g. `[CREEPER, PHANTOM]`. Edit in the file. |
| `bots.aim-smoothness-ms` | `aimsmoothness` | `0` | 0–200 | Aim smoothing in ms (0 = instant, like the original mod). |

`gear-persistence`:

| Value | On death |
|---|---|
| `keep_on_respawn_no_drop` | The bot keeps its best gear and drops nothing of it. |
| `keep_and_drop` | Keeps it and drops a copy. |
| `drop_and_lose` | Drops it and loses it. |

## ⚔️ combat

| Path | Key | Default | Values | What it does |
|---|---|---|---|---|
| `combat.target-priority` | `targetpriority` | `2.0` | -5 to 5 | Players vs. mobs: `5` = players only, `-5` = mobs only. |
| `combat.target-mode` | `targetmode` | `equal` | `closest`, `equal`, `farthest` | How the bots split the players. |
| `combat.trident` | `allowtrident` | `true` | true/false | Trident (phase 4+). |
| `combat.crossbow` | `allowcrossbow` | `true` | true/false | Crossbow (phase 3+). |
| `combat.mounted-spear` | `allowspear` | `true` | true/false | Spear charges on horseback (phase 4+). On foot the bot uses the sword. |
| `combat.projectile-inaccuracy` | `projinaccuracy` | `1.0` | 0–2 | Inaccuracy multiplier for arrows and tridents. |
| `combat.humanization` | `humanize` | `0.0` | 0–1 | Aim mistakes, missed hits and an irregular rhythm. The five options below are multiplied by it. |
| `combat.melee-miss-chance` | `meleemisschance` | `0.12` | 0–0.6 | Chance to miss a hit. |
| `combat.melee-delay-jitter` | `meleedelayjitter` | `4` | 0–12 | Random delay between hits, in ticks. |
| `combat.melee-reach-variance` | `meleereachvariance` | `0.35` | 0–1.5 | How much the hit reach varies. |
| `combat.melee-aim-offset` | `meleeaimoffset` | `0.25` | 0–1.5 | Aim offset on hits. |
| `combat.melee-rhythm-variance` | `meleespamvariance` | `3` | 0–10 | Variation in the hit rhythm. |

`target-mode`: `closest` = each bot goes for the closest player; `equal` = the bots are split evenly between the players; `farthest` = each bot goes for the farthest player.

> With `humanization: 0` (the default) the bots fight like the original mod: perfect aim and rhythm. Try `0.3`–`0.6` for bots that feel more human.

## 🏃 mobility

| Path | Key | Default | Values | What it does |
|---|---|---|---|---|
| `mobility.towering` | `allowtowering` | `true` | true/false | Towers and bridges near the target (up to 3 blocks horizontally). |
| `mobility.ender-pearls` | `allowpearl` | `true` | true/false | Ender pearls. |
| `mobility.pearl-cooldown-multiplier` | `pearlcooldownmult` | `1.0` | 0.1–5 | Ender pearl cooldown multiplier. |
| `mobility.pearl-dimension` | `pearldimension` | `nether` | `nether`, `both`, `overworld` | Where the bots use ender pearls. |
| `mobility.horses` | `allowhorse` | `true` | true/false | Horses (phase 4+). |
| `mobility.boats` | `allowboat` | `true` | true/false | Chase whoever is in a boat or swimming, and cross lakes by boat when faster. |
| `mobility.elytra` | `allowelytra` | `false` | true/false | Elytra flights to far targets. |
| `mobility.redistribute` | `allowredistribution` | `true` | true/false | Bots very far from the target reappear hidden near it. |
| `mobility.redistribute-distance` | `redistdistance` | `200` | 20–500 | Distance (blocks) from which a bot is redistributed. |
| `mobility.min-dimension-delay-seconds` | `minnetherdelay` | `30` | 0–600 | Minimum time before the bots follow the target to another dimension. |
| `mobility.max-dimension-delay-seconds` | `maxnetherdelay` | `60` | 0–600 | Maximum time before they follow. |

## 🧭 pathfinding

| Path | Key | Default | Values | What it does |
|---|---|---|---|---|
| `pathfinding.mode` | `pathmode` | `ASTAR` | `ASTAR`, `DUMB` | `ASTAR` plans paths; `DUMB` walks straight and improvises. |
| `pathfinding.greediness` | `pathgreediness` | `1.5` | 1–10 | A* greediness: higher = faster but worse paths. |
| `pathfinding.node-limit` | `pathnodes` | `2500` | 50–5000 | A* node limit per search. |
| `pathfinding.dynamic-node-limit` | `pathdynamicnodes` | `true` | true/false | Adjusts the node limit by itself from the computation time. `/manhunt settings` shows the effective value. |
| `pathfinding.dumb-fallback` | `pathfallback` | `true` | true/false | With no path, walk straight to the target. |
| `pathfinding.async` | `pathasync` | `true` | true/false | Compute paths off the main thread. |
| `pathfinding.debug-particles` | `pathdebug` | `false` | true/false | Shows the paths as particles to players with `manhuntstar.admin`. |

## 🎯 tactics

| Path | Key | Default | Values | What it does |
|---|---|---|---|---|
| `tactics.cave-ambush` | `caveambush` | `true` | true/false | Cave ambush with a bed. |
| `tactics.cave-ambush-cooldown-seconds` | `caveambushcooldown` | `1` | 0–3600 | Seconds between one bot and the next going for the ambush. |
| `tactics.auto-abilities` | `autocapacities` | `false` | true/false | Automatic TNT ambush and firework crossbow (locked in the original mod). |
| `tactics.firework-crossbow` | `fireworkcrossbow` | `false` | true/false | Firework crossbow (experimental in the original mod). |
| `tactics.bow-pressure` | `bowpressure` | `true` | true/false | Bow burst when a bot goes too long without hitting the player. |
| `tactics.silent-deaths` | `silentdeaths` | `true` | true/false | The bot farthest from each player (200+ blocks) vanishes and respawns closer. |
| `tactics.portal-entrance` | `portalentrance` | `true` | true/false | Bots arrive in another dimension through a portal the player can see. |

Details in [Bot Abilities](Bot-Abilities#-special-tactics).

## 🏁 manhunt

| Path | Key | Default | Values | What it does |
|---|---|---|---|---|
| `manhunt.spawn-mode` | `spawnmode` | `MANHUNT` | `MANHUNT`, `NORMAL` | `MANHUNT`: bots spawn in a ring and wait. `NORMAL`: they spawn at the point and hunt at once. |
| `manhunt.countdown-seconds` | `countdown` | `20` | 0–600 | Head start before the hunt. `0` = released as soon as someone leaves the ring. |
| `manhunt.countdown-on-ring-leave` | `countdownonleave` | `true` | true/false | The countdown starts when a player who was inside the ring leaves it. `false` = it starts as soon as the bots are created. |
| `manhunt.invulnerable-during-countdown` | `countdowninvulnerable` | `true` | true/false | Ring bots take no damage while waiting and during the countdown. |
| `manhunt.ring-radius` | `ringradius` | `0` | 0–64 (`auto` = 0) | Ring radius in blocks. `0` = automatic: 5 blocks + 1 for every 5 bots. |
| `manhunt.ring-center` | `ringcenter` | `auto` | `auto`, `manual` | `auto` = where the ring is created; `manual` = at the point set with `/manhunt ring point`. |
| `manhunt.late-join` | `latejoin` | `protected` | `hunted`, `protected`, `out` | Players who join during a hunt. |
| `manhunt.player-list-mode` | `playerlistmode` | `"off"` | `off`, `allowlist`, `blocklist` | How the player list is used. |
| `manhunt.player-list` | — | `[]` | names | The list. Edit with `/manhunt players add\|remove`. |
| `manhunt.ring-point` | — | — | — | Written by `/manhunt ring point`. |

Details in [The Hunt](The-Hunt).

> Keep `"off"` in quotes in the file: in YAML a bare `off` is read as `false`. (ManhuntStar accepts both, but quotes are clearer.)

## ✨ appearance

| Path | Key | Default | Values | What it does |
|---|---|---|---|---|
| `appearance.glow-hunters` | `glowhunters` | `false` | true/false | Outline visible through walls on the hunters. |
| `appearance.glow-hunters-color` | `glowhunterscolor` | `red` | a color | Hunters' glow color. |
| `appearance.glow-escapers` | `glowescapers` | `false` | true/false | Glow on the bots of escape groups. |
| `appearance.glow-escapers-color` | `glowescaperscolor` | `aqua` | a color | Escapers' glow color. |
| `appearance.show-name-tag` | `nametag` | `true` | true/false | Name visible above the bot. |

Colors: `red`, `dark_red`, `gold`, `yellow`, `green`, `dark_green`, `aqua`, `dark_aqua`, `blue`, `dark_blue`, `light_purple`, `dark_purple`, `white`, `gray`, `dark_gray`, `black`.

Shortcut: `/manhunt settings glowhunters true red` turns the glow on and sets the color at once.

## Accepted spellings

Some values have aliases, so these all work in commands and in the file:

| Option | Aliases |
|---|---|
| `pathmode` | `astar`, `a*` · `dumb`, `dumb*` |
| `ringcenter` | `auto`, `automatic` · `manual`, `fixed` |
| `latejoin` | `out`, `ignored` |
| `playerlistmode` | `off`, `false` · `allowlist`, `whitelist` · `blocklist`, `blacklist` |
| `targetmode` | `closest`, `nearest` · `equal`, `balanced`, `balance` · `farthest` |
| `pearldimension` | `nether`, `0` · `both`, `1` · `overworld`, `2` |

A number out of range is brought into it (`countdown 9999` becomes `600`). A value that can't be read at all is refused in a command, with the accepted options; in the file it is read as the option's default.
