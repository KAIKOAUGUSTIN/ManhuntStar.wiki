# 📦 Installation

ManhuntStar runs on the **server side** only: players join with a plain vanilla client and never need to install anything.

|  | Paper (plugin) | Fabric / NeoForge (mod) |
|---|---|---|
| **Server** | ✅ On the server only | ✅ On the server only |
| **Players** | Join with a vanilla client | Join with a vanilla client |
| **Singleplayer / LAN** | — | ✅ Install it on your own client |

## Requirements

| | Paper | Fabric | NeoForge |
|---|---|---|---|
| Minecraft | 26.2 or 26.3 | 26.2 or 26.3 | 26.2 or 26.3 |
| Java | 25 | 25 | 25 |
| Other | nothing | [Fabric API](https://modrinth.com/mod/fabric-api), Fabric Loader 0.20.1+ | NeoForge for that Minecraft version |

Folia is **not** supported.

## Paper (plugin)

1. Download `ManhuntStar-<version>.jar` from the [latest release](https://github.com/KAIKOAUGUSTIN/ManhuntStar/releases/latest), [Modrinth](https://modrinth.com/plugin/manhuntstar) or [Hangar](https://hangar.papermc.io/KAIKOAUGUSTIN/ManhuntStar).
2. Put it in the server's `plugins/` folder.
3. Start the server.

There is **one jar for both Paper 26.2 and 26.3**. No other plugins are needed.

Files: `plugins/ManhuntStar/`.

## Fabric or NeoForge (mod)

1. Download the jar for **your loader and your Minecraft version** from the [latest release](https://github.com/KAIKOAUGUSTIN/ManhuntStar/releases/latest), [Modrinth](https://modrinth.com/plugin/manhuntstar) or [CurseForge](https://www.curseforge.com/minecraft/mc-mods/manhuntstar). The name says which one it is:
   - `ManhuntStar-fabric-<version>+26.3.jar`
   - `ManhuntStar-neoforge-<version>+26.2.jar`
2. Put it in the `mods/` folder:
   - **On a server:** the server's `mods/` folder, then start the server.
   - **For singleplayer or LAN:** your own client's `mods/` folder, then open a world. Friends joining your LAN world don't need it; only the host does.
3. On Fabric, put [Fabric API](https://modrinth.com/mod/fabric-api) in the same `mods/` folder.

Unlike the plugin, the mods are built **once per Minecraft version**: a `+26.2` jar doesn't load on 26.3 and the other way around.

Files: `config/manhuntstar/`.

## Permission

Everything is under `/manhunt` and needs the **`manhuntstar.admin`** permission.

| Platform | Who has it by default | How to give it to others |
|---|---|---|
| Paper | Operators | Any permissions plugin (LuckPerms...) |
| Fabric | Operators (gamemaster level) | A permissions mod through `fabric-permissions-api` (LuckPerms works) |
| NeoForge | Operators (gamemaster level) | A permissions mod through NeoForge's permission API (node `manhuntstar.admin`) |

`manhuntstar.admin` also lets the player open the [Menu](Menu), see update notices on join and see the bots' paths as particles (when `pathfinding.debug-particles` is on).

## What the first start creates

```
plugins/ManhuntStar/            (config/manhuntstar/ on the mods)
├── config.yml                  all the options (see Configuration)
├── lang/                       en.yml, pt-br.yml, fr.yml, ru.yml, zh-cn.yml
├── skins/                      your own skin .png files and the skin cache
└── bots.yml                    the saved bots, groups and the hunt (after the first bot)
```

See [Files and Updating](Files-and-Updating) for every file.

Next: [Quick Start](Quick-Start).
