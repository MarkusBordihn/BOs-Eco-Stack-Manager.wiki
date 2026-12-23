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
  with a plain one, a written book never with another. Drops reserved for one player only merge with
  drops reserved for the same player.
- **Distance**: within `collect_radius` blocks (default `3`) horizontally and vertically. Under open
  sky, drops falling from a farm still merge up to 16 blocks above each other. Drops never merge
  through walls.
- **Stack size**: merged stacks stop at the item's own stack size and at `max_stack_size` (default
  `64`). Ender pearls stop at 16. What does not fit stays as a separate drop, nothing is lost.
- **Despawn timer**: the merged drop keeps the timer of the younger drop, so merging never makes
  items vanish sooner.
- **Position**: by default the existing drop stays where it is. With
  `move_position_to_last_drop=true` it moves towards the newest drop.

Drops already on the ground merge every `resting_merge_interval_seconds` (default `30`, `0` = off).
They have to lie still at the same height, with nothing between them, and fit completely into one
stack or pile. Drops on or up to two blocks above hoppers, chests, rails, pressure plates, tripwires or
water are left alone, so farms and redstone keep working.

## 📦 Oversized piles

With `oversized_stacks=true`, drops keep merging beyond the normal stack size, up to
`max_oversized_count` items (default `4096`, range 64 to 100,000) in one entity.

- A pile shows a normal stack on the ground and a label with the total, like `Andesite ×1,024`.
  The label uses the item's rarity color. Items in the tag `#eco_stack_manager:valuable_items`
  (diamonds, emeralds, netherite, beacons and more) are shown in gold. Data packs can add items to
  the tag.
- The label turns red when the pile despawns in less than 30 seconds.
- Players who also have the mod on their client see the label a bit higher above the item.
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

- `max_number_of_items_per_world` (default `256`) per dimension.
- `max_number_of_items_per_type` (default `128`) per item type in a dimension.

Set a limit to `0` to turn it off. Merging stays active either way. Configs from older versions keep
their own values, before 2.1.0 the defaults were `128` and `32`.

How the cleanup decides:

- **Only new drops trigger it.** Items loaded with a chunk count towards the limits, but loading a
  chunk never removes anything. Your storage room full of dropped items is safe.
- **It runs every 5 seconds**, so drops can exceed a limit for a short time.
- **Merging comes first.** Resting drops of the affected items are merged before anything is removed,
  even with `resting_merge_interval_seconds=0`.
- **Crowded areas go first**, there the smallest stacks, then the oldest.
- **New drops are safe** for `minimum_removal_age_seconds` (default `10`). A merged drop counts from
  its youngest part. With `300`, drops with the normal despawn time are never removed.
- **Never removed and not counted**: items with data (renamed, enchanted, damaged, written or
  otherwise changed), contents of broken containers, items dropped by players and death drops.
- **Oversized piles** are never removed, but they count towards the limits.

`verification_cycle` (default `64`) sets after how many handled drops the internal tracking is
cleaned of items that are already gone. The default fits almost every server.

## ⏱️ Despawn times

`despawn_seconds` sets the despawn time per item, item tag or mod:

```properties
despawn_seconds=minecraft:cobblestone=60, #minecraft:logs=600, create:*=-1
```

- `-1` means never. The item limits can still remove these drops.
- `0` removes matching drops right away.
- The longest possible time is 1938 seconds (about 32 minutes), because vanilla stores the age of an
  item in a small number. Larger values are capped, use `-1` for longer.
- An exact item name wins over a tag, a tag over a whole mod. If two tags match, the longer time
  wins.
- Despawn times apply to new drops only. Drops whose timer the game or another mod already changed
  keep it.
- They also apply to items on the `deny_list` and to display items.

Without an entry, items keep the vanilla time of 5 minutes.

## 💀 Death drop protection

With `protect_death_drops=true` (default), everything a player drops on death is marked and:

- is never merged by Eco Stack Manager. If Minecraft itself merges it with a drop right next to it,
  the whole stack is protected,
- is never removed by the item limits,
- despawns after `death_drop_despawn_seconds` (default `300`, `-1` = never).

The mark is saved with the item, so it survives chunk reloads and restarts. Death drops can still be
picked up by anyone, and `/eco_stack_manager collect` pulls them in as well.

## 🚫 What is left alone

These drops are never merged, counted or removed by the limits:

- items on the `deny_list`, and with a non-empty `allow_list` every item not on it,
- every item in a dimension on the `dimension_deny_list`,
- death drops (see above),
- display items: named, tagged by a command or another mod, floating (no gravity), invulnerable,
  never to be picked up, or with an unlimited lifetime set by something else,
- item entities added by other mods,
- items from Create while Create is installed.

The default `deny_list` keeps valuables separate: ancient debris, beacons, diamonds, diamond blocks,
dragon eggs, elytras, enchanted golden apples, nether stars, netherite blocks, ingots and scrap, and
totems of undying. Configs from older versions keep their own list.

Items that do not stack, like saddles, are never merged, but they count towards the limits. Damaged
tools and armor are items with data and do not count. On Minecraft 1.20.1 this applies to all tools
and armor, because the game stores the damage value on new ones as well.
