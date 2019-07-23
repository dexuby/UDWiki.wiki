    type: <Material>
    amount: <Amount>
    durability: <Durability>
    unbreakable: <True/False>
    flags:
    - '<Item Flag>'
    - ...
    skull-texture: <Encoded Skin Texture>

> type

The type is the material of the item, you can find a list of available materials for the latest version here: https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html
> amount

Self explaining.
> durability

The durability for a damagable item as a number.
> unbreakable

If the item should be unbreakable set this to true.
> flags

A list of item flags that should be applied to the item, you can find a list of available item flags for the latest version here: https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/inventory/ItemFlag.html
> skull-texture

The encoded skin texture you want to apply to the player head item if it is one.