    type: <Material>
    amount: <Amount> (Optional)
    durability: <Durability> (Optional)
    unbreakable: <True/False> (Optional)
    flags: (Optional)
    - '<Item Flag>'
    - ...
    skull-texture: <Encoded Skin Texture> (Optional)
    enchantments: (Optional)
    - '<Name>:<Level>'
    - ...
    potion-effects: (Optional)
    - '<Name>:<Duration>:<Amplifier>'
    - ...
    display-name: '<Display Name>' (Optional)
    lore: (Optional)
    - '<Lore Line>'
    - ...

> type

The type is the material of the item, you can find a list of available materials for the latest version here: https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html
> amount

The stack size that should be applied to the item.
> durability

The durability for a damagable item as a number.
> unbreakable

If the item should be unbreakable set this to true.
> flags

A list of item flags that should be applied to the item. You can find a list of available item flags for the latest version here: https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/ItemFlag.html
> skull-texture

The encoded skin texture you want to apply to the player head item if it is one.
> enchantments

A list of enchantments that should be applied to the item. The name is separated from the level by a double point. You can find a list of available enchantments for the latest version here: https://hub.spigotmc.org/javadocs/spigot/org/bukkit/enchantments/Enchantment.html
> potion-effects

A list of potion effects that should be applied to the item. The name, duration and amplifier are separated from each other by a double point. You can find a list of available potion effects for the latest version here: https://hub.spigotmc.org/javadocs/spigot/org/bukkit/potion/PotionEffectType.html
> display-name

The display name that should be applied to the item. Available color codes are listed below.
> lore

A list of lore lines that should be applied to the item. Available color codes are listed below.

![](https://www.spigotmc.org/attachments/example2-png.188806/)