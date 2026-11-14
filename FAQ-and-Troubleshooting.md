# ❓ FAQ and Troubleshooting

## Do players need to install anything?

No. ManhuntStar runs on the server; players join with a vanilla client. The mods only go on a client for singleplayer or for hosting a LAN world (and only the host needs them). See [Installation](Installation).

## I created bots and they just stand there.

They're waiting in the **ring** (`spawn-mode: MANHUNT`). Walk out of the ring to start the countdown, or run `/manhunt start`. A ring created far from everyone waits for someone to walk in and out of it. See [The Hunt](The-Hunt).

Other reasons a bot doesn't move:

- the hunt is **paused** (`/manhunt list` shows `paused`): `/manhunt resume`;
- there's nobody to hunt: everyone is in spectator, dead, out of the [player list](The-Hunt#player-list) or a late joiner with `late-join: out`;
- the group doesn't chase players (`/manhunt group <group> chaseplayers true`).

`/manhunt info <bot>` shows what a bot is doing right now.

## The bots are too strong / too weak.

- Pick another difficulty: `/manhunt create Hunter 3 easy` (or `medium`, `hard`). The default is `terminator`, the hardest. Change the default with `/manhunt settings defaultdifficulty medium`.
- Slow the phases down: `/manhunt settings phasemultiplier 2`.
- Start them at a lower phase: `/manhunt create Hunter 3 terminator 2`.
- Make them human: `/manhunt settings humanize 0.5`.
- Turn single abilities off: `allowpearl`, `allowtowering`, `allowtrident`, `allowcrossbow`, `allowhorse`, `allowboat`, `caveambush`, `bowpressure`...

See [Bots and Phases](Bots-and-Phases) and [Configuration](Configuration).

## How do I end a hunt?

`/manhunt remove all confirm`. Killing the bots isn't enough while `bots.respawn` is on.

## The bots keep coming back after a restart.

That's `bots.persistent: true`. Remove them with `/manhunt remove all confirm`, or turn the option off.

## The bots have the default skin.

The bot's name (or the `skin <player>` you gave) isn't a Mojang account, and the fallback couldn't be signed: the server can't reach MineSkin, or `general.mineskin-fallback-skin` is off. See [Skins](Skins).

## My name with spaces/accents/`%` doesn't work in commands.

Put it in quotes: `/manhunt create "Caçador %" 3`. Tab completion adds the quotes for you.

## Can other plugins see the bots as players?

No. The bots show up in TAB, in `/list` and in the player count, but they are vanilla **Mannequin** entities, not real players. Plugins and mods that look for players (another ManHunt plugin's tracking compass, for example) don't see them. On Paper, plugins can use the [API](API) to find them.

## Does it work on Folia, Spigot or Bukkit?

No. The plugin needs **Paper** 26.2 or 26.3 (Folia isn't supported). There are Fabric and NeoForge mods too.

## Which jar do I need?

| Server | Jar |
|---|---|
| Paper 26.2 or 26.3 | `ManhuntStar-<version>.jar` (one jar for both) |
| Fabric 26.2 | `ManhuntStar-fabric-<version>+26.2.jar` + Fabric API |
| Fabric 26.3 | `ManhuntStar-fabric-<version>+26.3.jar` + Fabric API |
| NeoForge 26.2 | `ManhuntStar-neoforge-<version>+26.2.jar` |
| NeoForge 26.3 | `ManhuntStar-neoforge-<version>+26.3.jar` |

All need **Java 25**.

## My config.yml changes are ignored / reset.

- After editing the file, run `/manhunt reload` (the `faststats` options need a restart).
- A YAML error (a typo, tabs, bad indentation) makes the file unreadable: ManhuntStar logs a warning, uses the defaults and **doesn't overwrite** your file. Fix the line the console points to and restart.
- An invalid value falls back to the option's default; a number out of range is brought into it.

## The server lags.

40 bots fighting each other ran at about 3 ms per tick in testing, but big worlds and many bots cost more. Try:

- fewer bots;
- a lower `pathfinding.node-limit` and `dynamic-node-limit: true`;
- `pathfinding.async: true` (the default);
- `pathfinding.debug-particles: false`.

## Limitations

- Other plugins and mods that look for players don't see the bots (see above).
- Bot and group names in the [Menu](Menu) are typed in chat.

## Reporting a bug

Open an [issue](https://github.com/KAIKOAUGUSTIN/ManhuntStar/issues/new/choose) with the **Bug report** form and include:

- the ManhuntStar version (`/version ManhuntStar` on Paper) and the server software and build;
- what happened and the steps to see it again;
- any error from the console or `logs/latest.log`;
- the parts of `config.yml` you changed, and your other plugins or mods.

Questions and ideas are welcome on [Discord](https://discord.gg/X6P447F7vx) or with the **Feature request** form. Security problems go **privately**: see [Contributing](Contributing#security).
