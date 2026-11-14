# 🤖 Bots and Phases

## What a bot is

Each bot is a vanilla **Mannequin** entity driven by ManhuntStar's AI. It looks and behaves like a player: it shows up in TAB with skin and ping, is counted in the server list and in `/list`, gets "joined/left the game" messages and vanilla death messages. Mobs attack it like a player (see [Bot Abilities](Bot-Abilities#-mobs-and-bots)). It is **not** a real player, though, so other plugins and mods that look for players don't see it (see [FAQ](FAQ-and-Troubleshooting)).

## 🎚️ Difficulties

Chosen in `/manhunt create <name> [amount] <difficulty>`, in the [Menu](Menu), or by default with `bots.default-difficulty` (`terminator`).

| Difficulty | Starting phase | Phase length | Damage taken | Damage dealt | Phase drop chance |
|---|---|---|---|---|---|
| `easy` | 1 | 300 s | ×1.00 | ×1.00 | 100% |
| `medium` | 2 | 180 s | ×0.95 | ×1.00 | 50% |
| `hard` | 4 | 250 s | ×0.90 | ×1.10 | 10% |
| `terminator` | 8 | 600 s | ×0.85 | ×1.15 | 0% |

- **Phase length** is multiplied by `bots.phase-duration-multiplier` (0.1–5).
- **Phase drop chance** is the chance to drop the phase's extra loot (food, golden apples, worn weapons) on death. Terminators drop none.
- Only the **Terminator** goes past phase 10, to its own final phase 12, wears netherite in phases 8–10 and holds a **totem of undying** in the offhand; the other difficulties stop at phase 10.
- `/manhunt create ... <difficulty> <phase>` starts the bots at another phase (1–10), lower or higher than the difficulty's own.

## 📈 Phases

Bots get stronger over time. The phase clock only runs **during the hunt**: not in the ring, not during the countdown, not during a pause and not while there's nobody huntable. When the server reaches a new phase for the first time, everyone sees *"[STRONGER BOTS] Phase N reached!"* and what it brings.

| Phase | Base gear | Unlocks |
|---|---|---|
| 1 | nothing | Chases, digs, bridges and gets by. |
| 2 | Wooden sword | Basic food. |
| 3 | Wooden sword | Crossbow, water bucket against fire, better food. |
| 4 | Leather armor, stone sword, shield | Loyalty trident, horses (with spear charges), bow bursts. |
| 5 | Golden helmet + iron chestplate, leggings and boots, iron sword, shield | Lava bucket, golden apples. |
| 6 | Iron armor with Protection I, iron sword, shield | Better drops, boats against targets in the water. |
| 7 | Golden helmet and boots + diamond chestplate and leggings, diamond sword, shield | Stronger drops. |
| 8 | Full diamond with Protection II, Sharpness II diamond sword, shield | — |
| 9 | Same as 8 | Ender pearl cooldown −50%. |
| 10 | Same as 8 | Ender pearl cooldown −75%. |
| 12 | Netherite with Protection II, netherite sword with Sharpness II and Knockback II | Terminator's final phase. |

Terminators wear **netherite** instead of diamond in phases 8–10. The base gear is a floor: a bot that already has something better (picked up or given with `/manhunt equip`) keeps it.

### ⚡ Phase jumps

The bots react to how far **you** are in the game. When the player a bot is hunting has:

| The player... | Bots jump to at least phase |
|---|---|
| a wooden sword or axe in hand | 2 |
| any iron (ingots, raw, ore, blocks) | 4 |
| more than 20 iron | 5 |
| 5 or more diamonds | 5 |
| is in the Nether | 5 |

Everyone sees a *"[PHASE JUMP]"* message with the reason. A bot that enters the Nether itself also goes to phase 5. Phases only go up, never down (except after a cave ambush respawn, see [Bot Abilities](Bot-Abilities#cave-ambush)).

Turn progression off for a group with `/manhunt group <group> phases false`.

## 🔥 Aggression

The last argument of `/manhunt create` (0–10, default 0), also in the menu. It only affects the **special abilities** (see [Bot Abilities](Bot-Abilities#-special-tactics)):

- the chance of an automatic TNT ambush in caves (with `tactics.auto-abilities: true`);
- the chance of an automatic firework crossbow shot (0 = never);
- how many arrows a bow burst fires (2 at the lowest, up to 6 at 10).

## 💀 Death, respawn and drops

With `bots.respawn: true` (default) a bot comes back **5 s** after dying. Where:

1. next to its **cave ambush bed**, if it has one (back to phase 1, regaining one phase every 5 s);
2. back in its **ring**, if it died before the hunt started;
3. at its own **spawn point** (`/manhunt spawnpoint <bot> [x y z]`);
4. at its **group's spawn point** (`/manhunt group <group> spawnpoint [x y z]`);
5. at a hidden spot 100–200 blocks from its target, out of their sight;
6. where it died.

On death the bot:

- drops its inventory, with `bots.drop-inventory: true` (default);
- drops the phase's extra loot, with the difficulty's drop chance;
- keeps or loses its best sword, pickaxe and armor according to `bots.gear-persistence`:

| `bots.gear-persistence` | Best gear |
|---|---|
| `keep_on_respawn_no_drop` (default) | Kept, not dropped. |
| `keep_and_drop` | Kept, and a copy is dropped. |
| `drop_and_lose` | Dropped and lost. |

A bot whose entity is removed from outside (another plugin, `/kill @e`...) comes back in the same place.

## 🍖 Health and hunger

- `bots.max-health` (1–500, default 20).
- `bots.invincible`: only the void and `/kill` hurt them.
- Bots get hungry, eat when they need to (`bots.auto-eat`), eat golden apples in combat from phase 5 (`bots.auto-golden-apple`) and put out fire with a water bucket from phase 3 (`bots.extinguish-with-water`).

## 💾 Saving

With `bots.persistent: true` (default) the bots, their groups, gear, rings, the hunt in progress and the pause are saved to `bots.yml` every few seconds and on shutdown, and come back after a restart. The file is written to a temporary file and swapped in at once, so a crash doesn't corrupt it.

## Looking at the bots

- `/manhunt list`: every bot with its phase, difficulty, health, group, target, location, kills and **what it's doing** (fighting, following a path, towering, crossing by boat, riding, eating, fleeing...).
- `/manhunt info <bot>`: the same plus hunger, aggression, speed and whether it's on the ground.
- The [Menu](Menu) → Bots → Manage bots.
