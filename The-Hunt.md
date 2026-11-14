# 🏁 The Hunt

How a hunt starts, who gets hunted, and how to control it while it runs.

## Spawn modes

`manhunt.spawn-mode` (`/manhunt settings spawnmode <MANHUNT|NORMAL>`):

| Mode | What happens on `/manhunt create` |
|---|---|
| `MANHUNT` (default) | The bots spawn in a **ring** facing its center and wait there until the hunt starts. |
| `NORMAL` | The bots spawn on the spot and hunt right away. |

## ⭕ The ring

While they wait in the ring, the bots jump, crouch, spin and look at the closest player and at each other. With `manhunt.invulnerable-during-countdown: true` (default) they take no damage while waiting and during the countdown.

**Radius** (`manhunt.ring-radius`, key `ringradius`): `0` (or `auto`) = automatic, 5 blocks + 1 for every 5 bots. Any other value is fixed, up to 64.

**Center** (`manhunt.ring-center`, key `ringcenter`):

| Value | Where the ring goes |
|---|---|
| `auto` (default) | Where it's created: your position, or the `at x y z` of `/manhunt create`. |
| `manual` | At the fixed point set with `/manhunt ring point [x y z]`. |

`/manhunt ring point` sets the point **and** switches the center to `manual`; `/manhunt ring point clear` clears it and switches back to `auto`. With `manual` but no point (or its world isn't loaded), the ring stays where you are and you get a warning.

`/manhunt ring` shows the radius, the center, the point and how many rings are waiting.

## ⏱️ The countdown (head start)

A ring has no owner. The **first player who was inside it and leaves** starts its countdown: a bar at the top of the screen, 3-2-1 titles and a sound. When it ends, that ring's bots are released: *"The hunt has begun! Run."*

| Option | Default | Effect |
|---|---|---|
| `manhunt.countdown-seconds` (`countdown`) | `20` | Length of the head start. `0` = the bots are released as soon as someone leaves the ring. |
| `manhunt.countdown-on-ring-leave` (`countdownonleave`) | `true` | `false` = the countdown starts as soon as the bots are created, without waiting for anyone to leave. |

- A ring created far from everyone waits for someone to walk in and out of it.
- Each ring has its own countdown; bots outside a ring keep hunting.
- `/manhunt start` releases **every** ring at once and skips the countdown.
- A ring bot that dies before the start comes back to the ring, not straight to hunting.

## 🎯 Who gets hunted

### Participants

The hunt starts when a ring releases its bots (or when bots spawn without a ring) and ends when no bot is left. Whoever is online at that moment takes part. A participant who leaves and comes back is still hunted. A hunt that started with nobody online (bots created from the console) treats the first player to join as a participant.

### Late joiners

`manhunt.late-join` (key `latejoin`) decides what happens to someone who joins **while the hunt is running**:

| Value | The player... |
|---|---|
| `protected` (default) | Is hunted, but protected for the ring's countdown time (at least 5 s), with a bar showing the seconds left. |
| `hunted` | Is a target right away. |
| `out` | Isn't hunted until the next hunt. |

The protection counts on the hunt clock, so it stops during a pause.

### Player list

`/manhunt players` and `manhunt.player-list-mode` (key `playerlistmode`):

| Mode | Effect |
|---|---|
| `off` (default) | Everyone can be hunted and trigger the ring. |
| `allowlist` | Only the listed players are hunted and trigger the ring. |
| `blocklist` | The listed players aren't hunted and don't trigger the ring. |

```
/manhunt players add Steve
/manhunt players remove Steve
/manhunt players mode allowlist
```

Names can be added for players who aren't online. Adding a name while the mode is `off` warns you that the list doesn't count yet.

Players who are dead, disconnected or in spectator mode aren't hunted.

### How the bots split the players

`combat.target-mode` (key `targetmode`):

| Value | Each bot goes for... |
|---|---|
| `equal` (default) | The players are split evenly between the bots. |
| `closest` | The closest player. |
| `farthest` | The farthest player. |

`combat.target-priority` (key `targetpriority`, -5 to 5, default 2) sets how much the bots prefer players over mobs: `5` = players only, `-5` = mobs only.

### Forced target

`/manhunt target <player>` sends **every** bot after one player, overriding the target mode and the player list. `/manhunt target clear` goes back to normal.

## ⏸️ Pause

`/manhunt pause`:

- every bot freezes where it is, even in the air, mounted or in a boat;
- the bots are invincible and don't think;
- the ring countdowns, the late-joiner protection, the phase timers and respawning stop;
- a bar tells everyone the hunt is paused.

`/manhunt resume` continues. The pause is saved with the bots, so it **survives a server restart**. `/manhunt list` shows `paused` as the bots' state.

## Ending a hunt

The hunt ends when no bot is left: `/manhunt remove all confirm` (or `/manhunt group <group> remove` for the last group). With `bots.respawn: true` (default), killing the bots isn't enough, since they come back 5 s later.
