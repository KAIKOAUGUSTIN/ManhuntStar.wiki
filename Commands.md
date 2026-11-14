# ⌨️ Commands

Everything lives under **`/manhunt`** and needs the **`manhuntstar.admin`** permission (operators have it by default, see [Installation](Installation#permission)). `/manhunt` or `/manhunt help` alone shows the help.

The verbs are the same everywhere: `create`/`remove` for bots and groups, `add`/`remove` for lists and `clear` to erase a value. Positions accept `~ ~ ~`; with no position, your own position is used (so from the console you must give one).

Arguments: `<required>` · `[optional]` · `a|b` = one of them.

## 🎮 Match

| Command | What it does |
|---|---|
| `/manhunt start` | Starts the hunt right away: releases every waiting ring and skips the countdown. |
| `/manhunt pause` | Freezes every bot where it is (even in the air, mounted or in a boat), invincible and not thinking, and stops the ring countdowns, the late-joiner protection, the phase timers and respawning. Broadcast to everyone. Survives a restart. |
| `/manhunt resume` | Ends the pause. |
| `/manhunt target <player>` | Every bot chases that player, overriding the target mode and the player list. |
| `/manhunt target clear` | Back to normal: the bots choose on their own again. |
| `/manhunt ring` | Shows the ring radius, the center mode, the fixed point and how many rings are waiting. |
| `/manhunt ring point [x y z]` | Sets a fixed point for the rings (here, or at the position) and switches `ring-center` to `manual`. |
| `/manhunt ring point clear` | Clears the point and switches `ring-center` back to `auto`. |
| `/manhunt players` | Shows the player list and its mode. |
| `/manhunt players add <player>` · `players remove <player>` | Edits the list (works for offline players too). |
| `/manhunt players mode <off\|allowlist\|blocklist>` | `off` = everyone; `allowlist` = only the listed players are hunted and trigger the ring; `blocklist` = the listed players aren't hunted and don't trigger the ring. |

More in [The Hunt](The-Hunt).

## 🤖 Bots

| Command | What it does |
|---|---|
| `/manhunt create <name> [amount] [difficulty] [skin <player>] [at <x y z>] [phase] [aggression]` | Creates bots. See below. |
| `/manhunt remove <bot>` | Removes the bot(s) with that name. |
| `/manhunt remove all` | Asks for confirmation. |
| `/manhunt remove all confirm` | Deletes every bot, including the save. |
| `/manhunt list` | Lists every bot: name, phase, difficulty, health, group, target, location, kills and what it's doing. |
| `/manhunt info <bot>` | Everything about one bot, plus hunger, aggression, speed and whether it's on the ground. |
| `/manhunt tp <bot> [player]` | Brings the bot(s) with that name to a player (or to you). |
| `/manhunt tp all [player]` | Brings every bot. |
| `/manhunt skin <bot> <player>` | Gives the bot(s) that player's skin. |
| `/manhunt spawnpoint <bot> [x y z]` | The bot's own respawn point (here, or at the position). |
| `/manhunt spawnpoint <bot> clear` | Removes it. |
| `/manhunt equip item <item>` | Puts the item in every living bot's hand (and a copy in its inventory). |
| `/manhunt equip armor <leather\|chainmail\|iron\|gold\|diamond\|netherite>` | Full armor of that tier on every living bot. |
| `/manhunt test <tnt-craft\|bow-burst\|firework-crossbow>` | Runs a special ability against you right now (see [Bot Abilities](Bot-Abilities#-special-tactics)). |

### `/manhunt create` in detail

```
/manhunt create <name> [amount] [difficulty] [skin <player>] [at <x y z>] [phase] [aggression]
```

| Argument | Values | Default |
|---|---|---|
| `name` | Any name; `%` is replaced by the number. In quotes if it has `%`, accents or spaces. | — |
| `amount` | 1 to 100 | 1 |
| `difficulty` | `easy`, `medium`, `hard`, `terminator` | `bots.default-difficulty` (`terminator`) |
| `skin <player>` | A Mojang account name | the name without `%` |
| `at <x y z>` | A position (`~ ~ ~` works) | your position, or the ring point with `ring-center: manual` |
| `phase` | 1 to 10 (after the difficulty, `skin` or `at`) | the difficulty's starting phase |
| `aggression` | 0 to 10 (right after the phase) | 0 |

The options always come in that order: `skin` before `at`, both before `phase`, and `phase` before `aggression`. A phase right after the amount isn't possible (it would be read as the difficulty), so give a difficulty, `skin` or `at` first. Examples:

```
/manhunt create Hunter
/manhunt create Hunter 5 hard
/manhunt create "Hunter%" 5 terminator skin Notch
/manhunt create Hunter 3 at 100 64 -200
/manhunt create Hunter 3 medium 6 8
/manhunt create Guard 2 easy skin Steve at ~ ~ ~10 3 0
```

With `spawn-mode: MANHUNT` (the default) the bots spawn in a ring and wait; with `NORMAL` they spawn on the spot and hunt at once. Names, groups and aggression are explained in [Bots and Phases](Bots-and-Phases).

## 👥 Groups

The group name comes **before** the action. A group is created by `/manhunt create` with the name you typed (`%` included).

| Command | What it does |
|---|---|
| `/manhunt group <group> role <hunter\|escape>` | Hunters chase; escapers run away. |
| `/manhunt group <group> enemy add <other>` · `enemy remove <other>` | Enemy groups fight each other. |
| `/manhunt group <group> spawnpoint [x y z]` · `spawnpoint clear` | The group's respawn point. |
| `/manhunt group <group> phases <true\|false>` | Turns phase progression on or off for the group's bots. |
| `/manhunt group <group> chaseplayers <true\|false>` | Whether the group goes after players. |
| `/manhunt group <group> remove` | Removes the group and its bots. |

More in [Groups and Roles](Groups-and-Roles).

## 🛠️ Settings and menu

| Command | What it does |
|---|---|
| `/manhunt settings` | Lists every option with its value and its path in `config.yml` (plus the effective A* node limit). |
| `/manhunt settings <option>` | Shows one option. |
| `/manhunt settings <option> <value>` | Changes it right away and writes `config.yml`. |
| `/manhunt reload` | Reloads `config.yml` and the language files. |
| `/manhunt menu` | Opens the [Menu](Menu) (players only). |

Every option and its key is in [Configuration](Configuration). A few shortcuts:

```
/manhunt settings ringradius auto          # same as 0
/manhunt settings glowhunters true red     # turns the glow on and picks the color at once
/manhunt settings language pt-br
```

## Quoting names

Names with `%`, accents or spaces go in quotes: `/manhunt create "Hunter%" 5`, `/manhunt group "Hunter%" role escape`. Tab completion already adds the quotes.
