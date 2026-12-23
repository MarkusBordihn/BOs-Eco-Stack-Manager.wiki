# ⌨️ Commands

All commands start with `/eco_stack_manager`.

| Command                               | Permission                          | Description                                      |
| ------------------------------------- | ----------------------------------- | ------------------------------------------------ |
| `/eco_stack_manager collect [radius]` | Operator (level 2)                  | Pulls drops and experience orbs to you.          |
| `/eco_stack_manager compact`          | `compact_permission_level` (2)      | Packs items in your inventory into blocks.       |
| `/eco_stack_manager stats`            | Operator (level 2)                  | Shows tracked drops and the busiest chunks.      |
| `/eco_stack_manager reload`           | Admin (level 3)                     | Reloads the configuration files.                 |
| `/eco_stack_manager debug true/false` | Operator (level 2)                  | Turns debug logging on or off.                   |

## 🧲 collect

`/eco_stack_manager collect [radius]` teleports every drop and experience orb within the radius to
your position, so you pick them up right away as far as your inventory has room. The radius goes
from 1 to 64 blocks, default 16. Drops that cannot be picked up yet, like freshly thrown items, and
display items (named, tagged, floating or invulnerable) stay where they are.

Note that this also pulls in the death drops of other players nearby.

## 📦 compact

`/eco_stack_manager compact` packs the items in your inventory into their block form, for example
9 iron ingots into 1 iron block, or 9 iron nuggets into an ingot and then into a block.

- Only recipes that work both ways are used: an iron block crafts back into 9 ingots, so it is
  allowed. Recipes that cannot be undone are never used.
- 3x3 and 2x2 crafting recipes are supported. Several steps run one after another, up to 8.
- Items with data, like renamed or enchanted ones, are never touched.

Who may use it is set with `compact_permission_level` in `commands.cfg`: `0` lets every player use
it, `2` (default) only operators.

## 📊 stats

`/eco_stack_manager stats` lists for every dimension:

- tracked and loaded item entities,
- tracked and loaded experience orbs,
- oversized piles and the items stored in them,
- the 3 chunks with the most drops. Click a line to get a teleport command into your chat.

Use it to find the farm or machine that floods your server with items.

## 🔄 reload

`/eco_stack_manager reload` reads all configuration files again. Changes apply right away, no
restart needed. New despawn times only affect drops that appear after the reload. Drops that were on
the `deny_list` when they appeared are handled once their chunk is loaded again.

## 🐞 debug

`/eco_stack_manager debug true` writes detailed messages about merging and cleanup into
`logs/debug.log`. Turn it off again with `/eco_stack_manager debug false`, it produces a lot of
output on busy servers.
