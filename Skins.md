# 🎨 Skins

## Where a bot's skin comes from

When bots are created, ManhuntStar looks for a skin in this order:

1. The skin of the **Mojang account** given with `skin <player>` in `/manhunt create`, or, without it, the account with the bot's name (the name without `%`). For example `/manhunt create Notch 3` uses Notch's skin.
2. If there's no such account (or Mojang can't be reached): a **`.png` file** you put in the `skins/` folder.
3. If there's none: the default **robot** skin that comes with ManhuntStar.

The fallback image (2 or 3) is sent **once** to [MineSkin](https://mineskin.org) to get a signature, which the game needs to show a custom skin. This needs `general.mineskin-fallback-skin: true` (default). With it off, bots without a Mojang skin get the game's default skin.

## Changing a skin

```
/manhunt skin <bot> <player>
```

Gives the bot(s) that player's Mojang skin (it only takes real accounts). With the shown name (`Hunter`) it changes every bot of that name; with a numbered name (`Hunter2`) only that one. The TAB entry updates right away.

In the [Menu](Menu), the *Create bots* form has a **Skin** field.

## Your own skin image

1. Put a Minecraft skin `.png` (64×64) in:
   - Paper: `plugins/ManhuntStar/skins/`
   - Mods: `config/manhuntstar/skins/`
2. Create bots with a name that isn't a Mojang account.

Only one image is used as the fallback, and once signed it is cached. To switch to another image, replace the `.png` and delete `skins/cache.yml`, then restart.

## Cache

Every skin found is kept in `skins/cache.yml`. A player's skin is looked up again after 7 days; the fallback is kept until you delete the file. A Mojang lookup that failed isn't cached, so the right skin comes back on the next creation.

## Network

Skins need outbound HTTPS to `api.mojang.com`, `sessionserver.mojang.com` and (for the fallback) `api.mineskin.org`. Servers that block outbound traffic get the game's default skin.
