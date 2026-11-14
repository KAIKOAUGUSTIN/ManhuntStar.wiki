# 📋 Menu

`/manhunt menu` opens a chest menu with everything the commands do. It needs `manhuntstar.admin` and works for players only (not the console). All its texts come from the language file, so it follows `general.language`.

The main screen shows the status (bots alive, hunt state, forced target, player list mode) and four sections.

## 🎮 Match

- **Start the hunt now**: releases every waiting ring (same as `/manhunt start`).
- **Pause / Resume the hunt** (same as `/manhunt pause` / `resume`).
- **Forced target**: pick a player and every bot chases them, or *No forced target* to go back to normal.

## 📏 Hunt rules

The options of the `manhunt` section (countdown, ring radius, late joiners...) plus:

- **Ring point**: left click sets it where you are (manual center); right click clears it (automatic center).
- **Player list**: the mode and the players. Click a player to add or remove them; *Add a player by name* is for someone who isn't online.

## 🤖 Bots

- **Create bots**: a form with the name, skin, amount, difficulty, starting phase and aggression, then *Create here*.
  - Name and skin are typed in chat (use `%` for the number; `-` as the skin uses the bot's name; `cancel` gives up).
  - Amount: left +1, right −1, shift ±5.
  - Starting phase: left +1, right −1 (*default* = the difficulty's).
- **Manage bots**: a page per bot head with phase, difficulty, health, kills and target. Left click: go to it · right click: bring it · shift + right click: remove it.
- **Groups**: left click switches the role · right click toggles chasing players · shift + right click removes the group and its bots.
- **Bring every bot to me** (same as `/manhunt tp all`).
- **Delete every bot**: asks for confirmation.

## ⚙️ Settings

Every other option, by category: General, Bots, Combat, Mobility, Pathfinding, Tactics and Appearance. Each option shows its name, a description and its value:

- on/off options: click to toggle;
- choices: click for the next one;
- numbers: left +, right −, shift = bigger step;
- glow: left toggles it, right changes the color.

Changes apply right away and are written to `config.yml`, like `/manhunt settings`.
