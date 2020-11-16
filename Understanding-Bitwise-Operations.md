## Bitwise Operations and Spawnflags
A bitwise operation operates on a `bit string` at the level of individual bits. The `spawnflags` property of an entity uses a bit string value to determine which flags are on and off. Each `flag` has a unique value that when enabled increases the spawnflags value by a set amount. An understanding of how binary and bits work is helpful for understanding this concept, however it can be shown by example.

Spawnflags use a base-2 system, or a binary numeral system. This means that each value, or bit, is a power of 2. Example:
```c#
2¹ = 2   |  2^1 = 2
2² = 4   |  2^2 = 4
2³ = 8   |  2^3 = 8
2⁴ = 16  |  2^4 = 16
```

For example, the `weapon_item_spawn` has 3 possible spawnflags:
```c#
1 : Enable Physics on spawned item
2 : Spawned Item Must Exist
8 : Infinite Items
```
The number represents the value spawnflags is increased by when the flag is enabled.\
So a `spawnflags` value of `2` would mean: the item must exist.\
A `spawnflags` value of `9` would mean: physics is enabled **AND** there is an infinite amount of the item.


However, the Windows 10 calculator actually has a very useful feature for visualizing this:
1. Open the Calculator app.
2. Click the `≡` dropdown, and select `Programmer`.

<img src="https://i.imgur.com/YPFMZPW.png" height="400">





* `spawnflags` - The value of `spawnflags` is a number that represents which flags are enabled. Each entity has a set of **[boolean](https://en.wikipedia.org/wiki/Boolean_data_type)** `spawnflags`, enabling one of the flags increases the value by a unique amount. This is known as a **[bitwise](https://en.wikipedia.org/wiki/Bitwise_operation)** operation. The value each flag is represented by can be found on the **[wiki](https://developer.valvesoftware.com/wiki/Category:Left_4_Dead_2_Entities)** or by setting the desired flags in Hammer.

Bitwise operations are better understood by demonstration, if you want more explaination then see **[this wiki page](https://github.com/Derpduck/L4D2-Comp-Stripper-Rework/wiki/Understanding-Bitwise-Operations)** to understand how it works and how to apply it to spawnflags.
