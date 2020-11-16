## Bitwise Operations and Spawnflags
A bitwise operation operates on a `bit string` at the level of individual bits. The `spawnflags` property of an entity uses a bit string value to determine which flags are on and off. Each `flag` has a unique value that when enabled increases the spawnflags value by a set amount. An understanding of how binary and bits work is helpful for understanding this concept, however it can be shown by example.

Spawnflags use a base-2 system, or a binary numeral system. This means that each value, or bit, is a power of 2. Example:
```c#
2⁰ = 1   |  2^0 = 1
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

<img src="https://i.imgur.com/YPFMZPW.png">

3. Select `DEC` for decimal.

<img src="https://i.imgur.com/Be4jg7d.png">

4. Select the `Bit toggling keypad`.

<img src="https://i.imgur.com/JayE5mX.png">

5. You will now see this display, each `0` represents a `bit`. Starting from the bottom right, click one of the bits to toggle it.
    * The value under each set of bits is the power of 2 that bit represents.

<img src="https://i.imgur.com/2PB7aXJ.png">

6. This will increase the overall value by the value of that bit.

<img src="https://i.imgur.com/IYFM95i.png">

For example, these bits represent the spawnflags value in our second example:

<img src="https://i.imgur.com/rPQNtxf.png">

Now, you can experiment with this to understand bitwise operations and how to calculate the spawnflags value.




