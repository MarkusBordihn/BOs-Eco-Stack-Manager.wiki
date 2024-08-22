# 🌟 Item Entity

The Item Entity is a special entity that represents an item stack lying on the ground.
It is created when an item is dropped, and despawned when it is picked up or after a certain amount
of time.

## ✨ Optimizations

This mod enhances the handling of Item Entities by:

- **Clustering items** within a range of 3 blocks.
- **Removing older or excessive items** to maintain server performance.
- **Removes the oldest items** first and adjust the lifespan based on the server load.
- **Server-side optimization** to avoid client-side lag or issues.

## 🕹️ Standard Vanilla Behavior

In vanilla Minecraft, Item Entities are only clustered if they meet the following conditions:

- Within a 0.5 block radius of each other.
- Only every 40 ticks (2 seconds).
- No dynamic adjustment based on server load.

## 🔧 Other Mods and Plugins Behavior

Most other mods and plugins don't keep track of the age of the items and don't adjust the lifespan
based on the server load.
These often require client-side modifications and processing to function properly.

## 🚀 Performance Improvements

With these optimizations, you can enjoy a smoother gaming experience without the lag caused by
uncollected items! 🌟

## Configuration Options ⚙️

The following configuration options are available for the Item Entity optimization:

- `allowList`: A list of items that should be only optimized, all other items will be ignored.
- `denyList` (default: "minecraft:diamond", "minecraft:diamond_block"): A list of items that should
  be ignored, all other items will be optimized.
- `collectRadius` (default: 3): The radius in which items are collected and merged.
- `maxNumberOfItemsPerWorld` (default: 128): The maximum number of items per world, regardless of
  the type. Use `0` to disable this limit.
- `maxNumberOfItemsPerType` (default: 32): The maximum number of items which share the same type.
  Use
  `0` to disable this limit.
- `maxStackSize` (default: 64): The maximum stack size for items.
- `movePositionToLastDrop` (default: false): Move the position of the item stack to the last drop
  item location. This could cause issues with other mods or plugins.
- `verificationCycle` (default: 64): The cycle in which the item verification is done. Lower values
  will increase the server load. Higher values will decrease the server load but increase the time
  until already removed items are detected and causing maybe unnecessary calculations.