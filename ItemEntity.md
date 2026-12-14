# 🌟 Item Entity

An item entity is an item stack lying on the ground. Mob farms, quarries and explosions can create
hundreds of them in seconds, and each one costs server time on every tick. Eco Stack Manager keeps
their number low without losing items.

Vanilla only merges drops that lie within half a block of each other, and while they rest only
every two seconds. Drops spread over a farm floor therefore stay separate.

All options on this page live in `config/eco_stack_manager/item_entity.cfg`, see
[Configuration](Configuration).

## 🧲 Merging

When a new drop appears, it is merged into a matching drop nearby:

- **Same item, same data**: only identical stacks merge. A renamed or enchanted sword never merges
  with a plain one, a written book never with another.
- **Distance**: within `collect_radius` blocks (default `3`) horizontally and vertically. Under open
  sky, drops falling from a farm still merge up to 16 blocks above each other.
- **Stack size**: merged stacks stop at the item's own stack size and at `max_stack_size` (default
  `64`). Ender pearls stop at 16. What does not fit stays as a separate drop, nothing is lost.
- **Despawn timer**: the merged drop keeps the timer of the younger drop, so merging never makes
  items vanish sooner.
- **Position**: by default the existing drop stays where it is. With
  `move_position_to_last_drop=true` it moves towards the newest drop.

## 📦 Oversized piles

With `oversized_stacks=true`, drops keep merging beyond the normal stack size, up to
`max_oversized_count` items (default `4096`, range 64 to 100,000) in one entity.

- A pile shows a normal stack on the ground and a label with the total, like `Andesite ×1,024`.
  The label uses the item's rarity color. Items in the tag `#eco_stack_manager:valuable_items`
  (diamonds, emeralds, netherite, beacons and more) are shown in gold. Data packs can add items to
  the tag.
- Players and hoppers take normal stacks from a pile. The pile refills itself until it is empty.
- Piles are saved with the world and survive chunk reloads and restarts.
- A pile is lost like a vanilla drop: when it burns, falls out of the world or despawns. Each merge
  resets the timer to the younger drop, so busy piles stay. `/kill @e[type=item]` removes whole
  piles.
- Items that do not stack, like tools or armor, never form piles.
- Setting `oversized_stacks=false` keeps existing piles, only new ones stop forming.

**Before removing the mod:** a pile keeps only its visible stack of up to 64 items, the rest is
lost. Pick up or store large piles first.

## 🧹 Item limits

Two limits cap the number of item entities:

- `max_number_of_items_per_world` (default `128`) per dimension.
- `max_number_of_items_per_type` (default `32`) per item type in a dimension.

Set a limit to `0` to turn it off. Merging stays active either way.

How the cleanup decides:

- **Only new drops trigger it.** Items loaded with a chunk count towards the limits, but loading a
  chunk never removes anything. Your storage room full of dropped items is safe.
- **Plain items go first**, oldest first.
- **Items with data** (renamed, enchanted, damaged, written or otherwise changed) are only removed
  when there are more than twice the limit, again oldest first.
- **Oversized piles and death drops are never removed** by the limits.

`verification_cycle` (default `64`) sets after how many handled drops the internal tracking is
cleaned of items that are already gone. The default fits almost every server.

## ⏱️ Despawn times

`despawn_seconds` sets the despawn time per item, item tag or mod:

```properties
despawn_seconds=minecraft:cobblestone=60, #minecraft:logs=600, create:*=-1
```

- `-1` means never.
- `0` removes matching drops right away.
- The longest possible time is 1938 seconds (about 32 minutes), because vanilla stores the age of an
  item in a small number. Larger values are capped, use `-1` for longer.
- An exact item name wins over a tag, a tag over a whole mod. If two tags match, the longer time
  wins.
- Despawn times apply to new drops only. Drops whose timer the game or another mod already changed
  keep it.

Without an entry, items keep the vanilla time of 5 minutes.

## 💀 Death drop protection

With `protect_death_drops=true` (default), everything a player drops on death is marked and:

- is never merged with other drops,
- is never removed by the item limits,
- despawns after `death_drop_despawn_seconds` (default `300`, `-1` = never).

The mark is saved with the item, so it survives chunk reloads and restarts. Death drops can still be
picked up by anyone, and `/eco_stack_manager collect` pulls them in as well.

## 🚫 What is left alone

These drops are never merged, counted or removed:

- items on the `deny_list`, and with a non-empty `allow_list` every item not on it,
- every item in a dimension on the `dimension_deny_list`,
- death drops (see above),
- display items that can never be picked up,
- item entities with their own name, for example set by a command or another mod,
- items from Create while Create is installed.

The default `deny_list` keeps valuables separate: ancient debris, beacons, diamonds, diamond blocks,
dragon eggs, elytras, enchanted golden apples, nether stars, netherite blocks, ingots and scrap, and
totems of undying. Configs from older versions keep their own list.

Tools, armor and other items that do not stack are never merged, but they count towards the limits.
