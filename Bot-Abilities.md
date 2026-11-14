# 🧠 Bot Abilities

What the bots can do, which phase unlocks it and the option that turns it off. Phases are explained in [Bots and Phases](Bots-and-Phases); every option is in [Configuration](Configuration).

## 🎯 Choosing a target

Each bot picks a target among players, hostile mobs and bots of [enemy groups](Groups-and-Roles), weighted by `combat.target-priority` (5 = players only, -5 = mobs only). How the players are split between the bots is `combat.target-mode` (see [The Hunt](The-Hunt#how-the-bots-split-the-players)).

## ⚔️ Combat

Melee follows a player's rules: **weapon cooldown**, **critical hits** when falling (the bots jump for crits), **sweep attacks**, sprint knockback and enchantments. The bots strafe, switch to their best sword automatically and pick up better gear from the ground.

| Ability | Phase | Option |
|---|---|---|
| Shield (blocks hits from the front, like a player's) | 4+ | — |
| Bow, with lead on moving targets and no shots into blocks | any (with a bow) | — |
| Crossbow | 3+ | `combat.crossbow` |
| Trident (loyalty) | 4+ | `combat.trident` |
| Lava bucket | 5+ | — |
| Golden apples in combat | 5+ | `bots.auto-golden-apple` |
| Water bucket against fire | 3+ | `bots.extinguish-with-water` |
| Eating when hungry | any | `bots.auto-eat` |
| Fleeing at low health | any | — |

**Sharp aim**: bows, crossbows, tridents and firework crossbows lead moving targets, and the bots don't waste shots when a block is in the way. `combat.projectile-inaccuracy` (0–2) scales the spread.

**Humanization** (`combat.humanization`, 0–1, default 0 = perfect like the original mod) adds aim mistakes, missed hits, a shorter reach and an irregular rhythm. Its strength is set by `melee-miss-chance`, `melee-delay-jitter`, `melee-reach-variance`, `melee-aim-offset` and `melee-rhythm-variance`. Each bot also walks a little differently (a slight drift, wobble and overshoot), so a pack doesn't move in a perfect line.

`general.respect-disabled-pvp: true` stops the bots from hitting players in worlds with PvP off.

## 🏃 Mobility

| Ability | Phase | Option | Details |
|---|---|---|---|
| Running, jumping, swimming, parkour | any | — | The bots move with a player's physics: sprint-jumps, step-ups, swimming and coming up for air. |
| Digging | any | — | Blocks break with time, crack animation, sound and drops, like a player's. |
| Bridging and pillaring | any | — | Placing blocks to cross gaps and climb; fast crouching bridges in the Nether. |
| Towers and bridges to skybases | any | `mobility.towering` | Only near the target (up to 3 blocks horizontally); how many bots build depends on how many chase the same player. Only blocks really placed by players count as a tower or skybase (forgotten after 30 minutes). |
| MLG | any | — | Falling fast near the ground, the bot places water (or a boat, always in the Nether) under itself and picks it up. |
| Ender pearls | any | `mobility.ender-pearls`, `pearl-cooldown-multiplier`, `pearl-dimension` | Rescue from the void and lava; Terminators also pearl towards the target. By default only in the Nether. Cooldown −50% in phase 9, −75% in phase 10. |
| Horses and spear charges | 4+ | `mobility.horses`, `combat.mounted-spear` | With the target 32+ blocks away, the bot finds an adult horse within 40 blocks, tames and saddles it and rides, galloping and jumping gaps. With the spear on it charges the target with the phase's spear, rides past, turns around and charges again; on foot it uses the sword. |
| Boats | any (swimmers: 6+) | `mobility.boats` | Chases whoever is in a boat (or swimming, from phase 6), rows along the surface, rams or boards the target's boat, and crosses lakes by boat when that beats walking around. |
| Elytra | any | `mobility.elytra` (off by default) | With the target 80+ blocks away and open sky: puts on the elytra, takes off with fireworks, lands near the target and puts the chestplate back. |
| Redistribution | any | `mobility.redistribute`, `redistribute-distance` | A bot more than 200 blocks (horizontally) from its target reappears hidden 50–100 blocks from it. |
| Following to other dimensions | any | `mobility.min/max-dimension-delay-seconds` | The bots follow the target to the Nether and the End after 30–60 s (a tenth of that in the End). |

Blocks the bots place only for a moment (water, leaves for water bridges, MLG blocks, lava, the ambush TNT) are always removed, even if the bot dies, is removed or changes worlds first, and everything is undone when the server stops.

## 🧭 Pathfinding

`pathfinding.mode: ASTAR` (default) plans paths with A* using the original mod's movement model: walking and sprinting, stepping up, falling up to 3 blocks, jumping 2–3 block gaps, pillaring up, digging down and through, placing blocks over gaps and crossing water by boat. Distant targets are approached in 96-block steps; skybases through an approach point. Paths are recomputed when they get stale or the target moves.

| Option | Default | What it does |
|---|---|---|
| `pathfinding.mode` | `ASTAR` | `DUMB` walks straight and improvises (detours, digging). |
| `pathfinding.greediness` | 1.5 | Higher = faster searches, worse paths. |
| `pathfinding.node-limit` | 2500 | Nodes per search (50–5000). |
| `pathfinding.dynamic-node-limit` | true | Lowers or raises the limit from the computation time. |
| `pathfinding.dumb-fallback` | true | With no path, walk straight. |
| `pathfinding.async` | true | A* on worker threads; the world is copied on the main thread first. |
| `pathfinding.debug-particles` | false | Shows the paths as particles to admins. |

**No idle bots**: bots far from every player keep moving and chasing.

## 🎭 Special tactics

### Cave ambush

`tactics.cave-ambush` (on by default). When a player is in a **cave** (Y below 60, no sky light), a bot chasing them is taken to a hidden spot **50–130 blocks away in the same cave** and places a **red bed**. While the bed exists and the player stays in that cave, the bot respawns next to it, back at phase 1 and regaining one phase every 5 s. If the player leaves the cave or the bed is broken, the ambush ends and the cave's bots die. `tactics.cave-ambush-cooldown-seconds` (default 1) is the time between one bot and the next going for the ambush.

### Bow burst (bow pressure)

`tactics.bow-pressure` (on by default), phase 4+. When a bot goes too long without hitting the player, it stops, draws the bow as much as needed and fires **2 to 6 arrows** (more with higher aggression). It only shoots if the arrow can actually reach the player, counting the height difference.

### TNT ambush

The bot shows up behind the player in the cave, sneaks in, places and lights a TNT near them and runs away. Automatic only with `tactics.auto-abilities: true` (off by default, locked in the original mod); the chance grows with the bot's aggression.

### Firework crossbow

`tactics.firework-crossbow` (off by default, experimental in the original mod), phase 5+. A flight duration 3 rocket, fired only when the player is in range (about 64 blocks, nothing in the way) and the rocket reaches them before exploding. Automatic only with aggression above 0.

### Silent deaths

`tactics.silent-deaths` (on by default). Every second, the bot **farthest** from each player, if it's 200+ blocks away, vanishes quietly and respawns closer. Ring bots are left out.

### Portal entrance

`tactics.portal-entrance` (on by default). When the bots follow a player to another dimension, a Nether portal appears **somewhere the player can see** and the bots come out of it one by one. Off: they arrive hidden near the player, with no portal.

### Testing an ability

`/manhunt test <tnt-craft|bow-burst|firework-crossbow>` runs one against you right now. It needs a bot that's alive, targeting you, in the same world, free and in the needed phase; `tnt-craft` also needs you in a cave and `firework-crossbow`/`bow-burst` need you in range. If it can't run, the message says why.

## 👾 Mobs and bots

With `bots.mobs-attack-bots: true` (default), hostile mobs attack the bots like players, following the game's rules:

- zombies, skeletons, creepers and the like target the nearest visible bot;
- mobs with a brain (piglins, hoglins, the warden...) get the bot as a target too;
- slimes and magma cubes deal contact damage;
- piglins ignore whoever wears gold; endermen and zombified piglins only fight back; spiders only attack in the dark.

`bots.mobs-that-ignore-bots` lists mob types that never target the bots, e.g.:

```yaml
bots:
  mobs-that-ignore-bots: [CREEPER, PHANTOM]
```

## ⚡ Performance

In testing, 40 bots fighting each other kept the server at about 3 ms per tick (the limit is 50 ms). The A* runs off the main thread on copies of the chunks, and every bot runs in a single global tick. If a server struggles, lower `pathfinding.node-limit`, keep `dynamic-node-limit` on, or use fewer bots.
