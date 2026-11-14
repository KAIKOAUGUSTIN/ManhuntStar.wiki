# 👥 Groups and Roles

## What a group is

Bots created together belong to a **group** named exactly as typed in `/manhunt create`, `%` included:

```
/manhunt create Hunter 3          → group "Hunter"    (Hunter1, Hunter2, Hunter3)
/manhunt create "Runner%" 2       → group "Runner%"   (Runner1, Runner2)
```

Creating more bots with the same name adds them to the same group (group names ignore case). Groups are saved with the bots.

All group commands take the group name **first**:

```
/manhunt group <group> <action> ...
```

Names with `%`, accents or spaces go in quotes: `/manhunt group "Runner%" role escape`.

## Roles

| Role | Behavior |
|---|---|
| `hunter` (default) | Chases its targets. |
| `escape` | Runs away from its targets. |

```
/manhunt group "Runner%" role escape
```

Hunters and escapers can glow in different colors: `appearance.glow-hunters` / `glow-hunters-color` and `appearance.glow-escapers` / `glow-escapers-color` (see [Configuration](Configuration#-appearance)).

## Enemy groups

Groups that are enemies fight each other, so you can stage bot-versus-bot battles:

```
/manhunt create Red 5
/manhunt create Blue 5
/manhunt group Red enemy add Blue
/manhunt group Blue enemy add Red
/manhunt group Red chaseplayers false
/manhunt group Blue chaseplayers false
```

`enemy remove <other>` undoes it. Enemy bots are among the targets a bot picks from, next to players and hostile mobs.

## Other group options

| Command | What it does |
|---|---|
| `/manhunt group <group> chaseplayers <true\|false>` | Whether the group goes after players at all. |
| `/manhunt group <group> phases <true\|false>` | Turns phase progression on or off for the group's bots. |
| `/manhunt group <group> spawnpoint [x y z]` | Where the group's bots respawn (here, or at the position). |
| `/manhunt group <group> spawnpoint clear` | Back to the normal respawn spot. |
| `/manhunt group <group> remove` | Deletes the group and **its bots**. |

A bot's own spawn point (`/manhunt spawnpoint <bot>`) wins over its group's. The full respawn order is in [Bots and Phases](Bots-and-Phases#-death-respawn-and-drops).

## In the menu

`/manhunt menu` → **Bots** → **Groups** shows every group with its role, whether it chases players and its enemies:

- left click: switch the role;
- right click: toggle chasing players;
- shift + right click: remove the group and its bots.
