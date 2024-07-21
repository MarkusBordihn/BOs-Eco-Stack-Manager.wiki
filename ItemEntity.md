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
