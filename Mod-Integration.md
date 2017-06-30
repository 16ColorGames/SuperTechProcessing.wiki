# Content Addition

CraftTweaker support is included, with the following methods:
## mods.supertech.processing.addRolling(ItemStack, IIngredient, int);
This script is used to add a new recipe to the roller. An example usage is as follows:
`mods.supertech.processing.addRolling(<minecraft:stick>, <ore:foilIron>, 100);`
This will add a recipe that turns a piece of iron foil into a stick, which will take 1000 rf.
## mods.supertech.processing.addExtrusion(ItemStack, IIngredient, int);
This script is used to add a new recipe to the extruder. This functions identically to the addRoller method, but adds to the extruder instead.