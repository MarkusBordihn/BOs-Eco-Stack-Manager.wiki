# ⚙️ Configuration

The configuration files are in `config/eco_stack_manager/`. They are created with the defaults on
the first start. After editing, run `/eco_stack_manager reload` or restart the server.

## 📄 item_entity.cfg

| Key                             | Default   | Range         | Description                                               |
| ------------------------------- | --------- | ------------- | --------------------------------------------------------- |
| `collect_radius`                | `3`       | 0–64          | Merge radius for drops in blocks.                         |
| `max_stack_size`                | `64`      | 1–64          | Largest merged stack without oversized piles.             |
| `move_position_to_last_drop`    | `false`   |               | Moves merged drops towards the newest drop.               |
| `oversized_stacks`              | `false`   |               | Merges beyond the stack size into labeled piles.          |
| `max_oversized_count`           | `4096`    | 64–100,000    | Largest pile.                                             |
| `max_number_of_items_per_world` | `256`     | `0` = off     | Item limit per dimension.                                 |
| `max_number_of_items_per_type`  | `128`     | `0` = off     | Item limit per item type and dimension.                   |
| `minimum_removal_age_seconds`   | `10`      | 0–300         | New drops are safe from the limits for this long.         |
| `resting_merge_interval_seconds` | `30`     | 0–3600        | Seconds between merges of resting drops, `0` = off.       |
| `allow_list`                    | empty     |               | If set, only these items are handled.                     |
| `deny_list`                     | valuables |               | Items that are never merged or limited.                   |
| `dimension_deny_list`           | empty     |               | Dimensions where drops are not handled.                   |
| `despawn_seconds`               | empty     | -1–1938       | Despawn time per item, tag or mod.                        |
| `protect_death_drops`           | `true`    |               | Keeps player death drops away from merging and limits.    |
| `death_drop_despawn_seconds`    | `300`     | -1–1938       | `-1` = never. Needs `protect_death_drops=true`.           |
| `verification_cycle`            | `64`      | 1–1000        | Handled drops between two cleanups of the tracking data.  |

Details: [Item Entity](ItemEntity).

## 📄 experience_orb.cfg

| Key                          | Default | Range     | Description                                    |
| ---------------------------- | ------- | --------- | ---------------------------------------------- |
| `collect_radius`             | `4`     | 0–64      | Merge radius for orbs, `0` turns merging off.  |
| `move_position_to_last_drop` | `false` |           | Moves merged orbs towards the newest orb.      |
| `dimension_deny_list`        | empty   |           | Dimensions where orbs are not handled.         |
| `remove_stale_orbs`          | `true`  |           | Removes orbs older than the stale age.         |
| `stale_orb_age_seconds`      | `6000`  | 300 and up | Stale age, 100 minutes by default.            |

Details: [Experience Orb](ExperienceOrb).

## 📄 commands.cfg

| Key                        | Default | Range | Description                                                |
| -------------------------- | ------- | ----- | ---------------------------------------------------------- |
| `compact_permission_level` | `2`     | 0–4   | Who may use `compact`: `0` = everyone, `2` = operators.    |

Details: [Commands](Commands).

## 📝 Lists

`allow_list`, `deny_list` and `despawn_seconds` take comma-separated entries. Each entry can be:

- an item name: `minecraft:diamond`
- an item tag: `#minecraft:logs`
- a whole mod: `create:*`

`dimension_deny_list` takes dimension names like `minecraft:the_nether`, or `mod_id:*` for every
dimension of a mod.

`despawn_seconds` pairs each entry with seconds: `entry=seconds`. An exact name wins over a tag, a
tag over a whole mod.

The `deny_list` always wins over the `allow_list`.

## 💡 Examples

**Mob farm server with large piles:**

```properties
oversized_stacks=true
max_oversized_count=10000
despawn_seconds=minecraft:rotten_flesh=60, minecraft:bone=120, minecraft:arrow=60
```

**Only merge, never remove anything:**

```properties
max_number_of_items_per_world=0
max_number_of_items_per_type=0
```

**Keep logs longer and leave a whole mod alone:**

```properties
despawn_seconds=#minecraft:logs=1200
deny_list=minecraft:diamond, minecraft:netherite_ingot, examplemod:*
```

**Keep death drops until the player returns:**

```properties
death_drop_despawn_seconds=-1
```

## ⚠️ Invalid values

Invalid values never break the mod. They are reported in the server log and replaced by a safe
value:

- Not a number or not `true`/`false`: the default, after a reload the last valid value.
- Too large: capped to the maximum, for example a `collect_radius` of 100 becomes 64.
- Too small: the default, after a reload the last valid value. A `stale_orb_age_seconds` below 300
  becomes 300.
- A `compact_permission_level` outside 0–4: the default, after a reload the last valid value.
- A list entry that is not a valid name, tag or mod, or a `despawn_seconds` entry without valid
  seconds: skipped.

Your entry stays in the file so you can fix it. Missing keys are added with their default.

## ❓ FAQ

**Can I disable the automatic cleanup?**
Yes. Set both item limits to `0`. Merging stays active.

**Will I lose experience?**
Not by merging, the values are added up. Only orbs older than `stale_orb_age_seconds` are removed.
Set `remove_stale_orbs=false` to keep them.

**Are my items safe when I die?**
Yes. With `protect_death_drops=true` (default) your death drops are never merged or removed by the
limits. Set `death_drop_despawn_seconds=-1` to keep them until you return.

**Why do players see a name above piles?**
The amount is shown as the item's name, so vanilla clients can display it without a client mod.
