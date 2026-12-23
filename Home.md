# 🌍 Welcome to the Eco Stack Manager wiki!

Eco Stack Manager keeps dropped items and experience orbs under control on busy servers. It merges
drops, caps the number of item entities and can pack thousands of items into a single pile on the
ground. Everything runs on the server: players join with a plain vanilla client, no client mod
needed.

Supported loaders: Forge, Fabric and NeoForge (NeoForge from Minecraft 1.21.1 on).

## 🚀 Version 2.0: rebuilt from the ground up

Version 2.0 is a rewrite of the mod. The merging and cleanup logic was rebuilt, and a long list of
new features came on top:

- **Oversized piles**: up to 100,000 items of one kind in a single entity, labeled like
  `Cobblestone ×1,024`, saved with the world and usable by players and hoppers.
- **Death drop protection**: the items of a dead player are never merged or cleaned up by the mod,
  and you decide how long they stay.
- **Despawn times per item, tag or mod**: let cobblestone vanish after a minute and keep logs for
  ten.
- **Smarter limits**: only new drops trigger the cleanup, loading a chunk never deletes items, and
  named, enchanted or otherwise special items are never removed.
- **Item tags and whole mods in every list**, for example `#minecraft:logs` or `create:*`.
- **Commands** to collect nearby drops, pack ingots into blocks, find the chunks with the most drops
  and reload the configuration without a restart.
- **No lost items or experience**: merges add up exactly, also across the vanilla stack limit and
  for very large orbs.

Version 2.1 also merges drops that already lie on the ground, keeps new drops, container contents and
items dropped by players safe from the limits, and leaves display items alone.

Each release is checked by automated unit, game and client tests on every supported loader.

## 📖 Pages

- [Item Entity](ItemEntity): merging, oversized piles, item limits, despawn times and death drops.
- [Experience Orb](ExperienceOrb): merging orbs and removing stale ones.
- [Commands](Commands): `collect`, `compact`, `stats`, `reload` and `debug`.
- [Configuration](Configuration): every option, the list syntax and examples.

## 🤝 Compatibility

- **Clumps**: when Clumps is installed, experience orbs are left to Clumps. Item handling stays
  active.
- **Get It Together, Drops!**: when it is installed, item merging, item limits and despawn times are
  left to it. Existing oversized piles keep working.
- **Adaptive Performance Tweaks**: turns off its own item and experience orb features when Eco Stack
  Manager is installed, so both mods run side by side.
- **Create**: items from Create are not touched while Create is installed, because Create handles
  its item entities itself.

## 🐛 Issues and ideas

Found a bug or missing a feature? Open an issue on
[GitHub](https://github.com/MarkusBordihn/BOs-Eco-Stack-Manager/issues).
