# 🌟 Experience Orb

Experience orbs pile up quickly in mob farms and cost server time on every tick. Vanilla only merges
orbs of the same value that almost touch each other, so a busy farm floor fills up with hundreds of
them.

All options on this page live in `config/eco_stack_manager/experience_orb.cfg`, see
[Configuration](Configuration).

## 🧲 Merging

When a new orb appears, it is merged into an orb nearby:

- **Any value**: orbs merge regardless of their experience value.
- **Distance**: within `collect_radius` blocks (default `4`, up to `64`) in every direction. `0`
  turns merging off.
- **No experience lost**: the values add up exactly. A merged orb holds at most 32,767 experience,
  the largest value vanilla can save. Further orbs start a new one instead of losing the rest.
- **Despawn timer**: the merged orb keeps the timer of the younger orb.
- **Position**: by default the existing orb stays where it is. With
  `move_position_to_last_drop=true` it moves towards the newest orb.
- **Ghost orbs**: orbs with 0 or less experience are invisible, give nothing and are removed right
  away.

## 🧹 Stale orbs

Because each merge keeps the younger timer, an orb in a running farm can live forever. With
`remove_stale_orbs=true` (default), orbs older than `stale_orb_age_seconds` (default `6000`, that is
100 minutes) are removed. The check runs every 10 seconds. Values below 300 seconds are raised to
300, the vanilla despawn time.

The age restarts when the chunk is unloaded and loaded again, because vanilla does not save it. Set
`remove_stale_orbs=false` to keep every orb.

## 🚫 What is left alone

- Orbs in a dimension on the `dimension_deny_list`.
- Named, floating or invulnerable orbs, for example decoration placed by a command.
- All orbs while Clumps is installed, Clumps handles them then.
