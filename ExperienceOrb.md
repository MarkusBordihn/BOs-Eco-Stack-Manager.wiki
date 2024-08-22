# 🌟 Experience Orb

Experience Orbs can cause lag in large monster farms or if they are left uncollected.

## ✨ Optimizations

This mod enhances the handling of Experience Orbs by:

- **Clustering orbs** within a wider range of 4 blocks.
- **Combining orbs** regardless of their ID and XP values.
- **Removing older or excessive orbs** to maintain server performance.
- **Server-side optimization** to avoid client-side lag or issues.
- **Removed ghost orbs** that are not visible with <= 0 exp, but still exist.

## 🕹️ Standard Vanilla Behavior

In vanilla Minecraft, Experience Orbs are only cluster if they meet the following conditions:

- Within a 0.5 block radius of each other.
- Their IDs are more than 40 numbers apart.
- Have the same XP values.

## 🔧 Other Mods and Plugins Behavior

Most other mods and plugins do not alter the XP values of existing Experience Orbs, opting instead
for custom Experience Orbs.
These often require client-side rendering and processing to function properly.

## 🚀 Performance Improvements

With these optimizations, you can enjoy a smoother gaming experience without the lag caused by
uncollected Experience Orbs! 🌟

## Configuration Options ⚙️

The following configuration options are available for the Experience Orb optimization:

- `collectRadius` (default: 4): The radius in which experience orbs are collected and merged. Use
  `0` to disable this feature.
- `movePositionToLastDrop` (default: false): Move the position of the item stack to the last drop
  item location. This could cause issues with other mods or plugins.
