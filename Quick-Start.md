# 🎯 Quick Start

## Your first hunt

1. Join as an operator and run:
   ```
   /manhunt create Hunter 3
   ```
   (or open `/manhunt menu` → **Bots** → **Create bots**). Three hunters, `Hunter1`, `Hunter2` and `Hunter3`, appear in a **ring** around you and wait, jumping and looking around.
2. **Walk out of the ring.** A countdown starts (20 seconds by default) with a bar at the top of the screen and 3-2-1 titles. This is your head start.
3. When it ends, the hunters come after you. **Run!**

Can't wait? `/manhunt start` releases every ring right away.

## Handy commands during a hunt

| Command | What it does |
|---|---|
| `/manhunt pause` · `/manhunt resume` | Freezes every bot where it is (invincible, not thinking) and stops every clock / continues |
| `/manhunt list` | Every bot with its health, phase, target, location and what it is doing |
| `/manhunt target <player>` | Every bot chases one player (`target clear` to go back to normal) |
| `/manhunt tp all` | Brings every bot to you |
| `/manhunt remove all confirm` | Deletes every bot, including the save |

## Tuning it

- Easier hunters: `/manhunt create Hunter 3 easy` (difficulties: `easy`, `medium`, `hard`, `terminator`; the default is `terminator`).
- A longer head start: `/manhunt settings countdown 60`.
- Hunters that glow through walls: `/manhunt settings glowhunters true red`.
- Bots that spawn exactly where you are, with no ring: `/manhunt settings spawnmode NORMAL`.
- Your language: `/manhunt settings language pt-br` (also `fr`, `ru`, `zh-cn`).

Everything else is in [Configuration](Configuration) and in the [Menu](Menu).

## Bot names

Each bot gets the name you typed plus a number: `/manhunt create Hunter 3` makes `Hunter1`, `Hunter2` and `Hunter3`. Put `%` where you want the number: `/manhunt create "Hunter #%" 5` makes `Hunter #1` ... `Hunter #5`.

Above their heads, in TAB, in chat and in death messages they all show the **name you typed, without the `%`** (`Hunter`, `Hunter #`).

In commands that take a bot (`remove`, `tp`, `skin`, `spawnpoint`), the numbered name picks **one** bot and the shown name picks **all of them**: `/manhunt remove Hunter2` removes one, `/manhunt remove Hunter` removes the three.

The bots also join a **group** named exactly as you typed it, `%` included (`Hunter`, `"Hunter #%"`); creating more bots with the same name adds them to it. See [Groups and Roles](Groups-and-Roles).

Names with `%`, accents or spaces go **in quotes**. Tab completion adds the quotes for you.

Next: [The Hunt](The-Hunt) explains the ring and the rules in detail.
