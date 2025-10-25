## EntityLivingBase Expansion
**Import**:
```ZenScript
import crafttweaker.entity.IEntityLivingBase
```

**Getter**:
```ZenScript
player.baubles // returns the container as mods.baubles.IContainer
```

## IContainer
**Import**:
```ZenScript
import mods.baubles.IContainer;
```
| **Method**                                     | **Description**                                                                           |
|------------------------------------------------|-------------------------------------------------------------------------------------------|
| IItemStack getStack(int slot)                  | returns the IItemStack at the given slot                                                  |
| void setStack(int slot, IItemStack stack)      | sets the IItemStack at the given index                                                    |                                                                         |                                                                                                                                                                        |
| String asString()                              | returns `baubles`                                                                         |
| int getContainerSize()                         | returns the container size as int                                                         |
| Iterable<IItemStack> iterator()                | you can use a for-loop on the container to iterate over its IItemStacks.                  |
| int indexOf(IItemStack crtStack, int start)    | gets the index of the stack in the baubles. returns -1 if not exists.                     |
| void modifySlot(String typeName, int modifier) | modify slots of this type, base on current slots                                          |
| void configSlot(String typeName, int modifier) | edit config if this type is among basic types or json if not. this type must be existing. |
| String getTypeInSlot(int slot)                 | returns the name of this slot's type                                                      |


| **Getter**         | **Description**                   |
|--------------------|-----------------------------------|
| int containerSize  | returns the container size as int |

## Event

| **Class**                              | **Description**   | **Getter**         |
|----------------------------------------|-------------------|--------------------|
| mods.baubles.BaublesEvent.Equip.Pre    | equipping check   | entity, stack, ret |
| mods.baubles.BaublesEvent.Equip.Post   | after equipped    | entity, stack      |
| mods.baubles.BaublesEvent.Unequip.Pre  | unequipping check | entity, stack, ret |
| mods.baubles.BaublesEvent.Unequip.Post | after unequipped  | entity, stack      |
| mods.baubles.BaublesEvent.WearingTick  |                   |                    |

## Example

```ZenScript
import crafttweaker.entity.IEntityLivingBase;
import crafttweaker.potions.IPotion;
import crafttweaker.potions.IPotionEffect;
import crafttweaker.item.IItemStack;
import mods.baubles.BaublesEvent.Unequip.Post as UnequipPost;

val targetItem = <baubles:tire>;
val luckPot    = <potion:minecraft:luck>;
val eff = luckPot.makePotionEffect(20 * 300, 0, false, true);

events.onPlayerTick(function(event as crafttweaker.event.PlayerTickEvent) {
    val player = event.player;
    if (player.world.remote || player.health <= 0) return;

    val baubles = player.baubles;
    if (isNull(baubles)) return;

    val stack = baubles.getStack(0);
    
    if (!isNull(stack)){
        val hasTarget = stack.name == targetItem.name;
        val alreadyHas = player.isPotionActive(luckPot);

        if (hasTarget && !alreadyHas) {
            player.addPotionEffect(eff);
        }
    }
});

events.onUnequipPost(function(event as UnequipPost) {
    val entity = event.entity;
    if (entity.world.remote || entity.health <= 0) return;
    val alreadyHas = entity.isPotionActive(luckPot);
    val shouldRemove = event.stack.name == targetItem.name;

    if (alreadyHas && shouldRemove) {
        entity.removePotionEffect(luckPot);
    }
});
```