As of version 0.7.0, this mod has out-of-the-box MineTweaker support for adding and removing Drying Basin and Squeezer recipes.
Below you can find several examples showing all the functionality for handling the recipe registries.

```
// DryingBasin
// inputStack, inputFluid, outputStack, outputFluid, duration
mods.integrateddynamics.DryingBasin.addRecipe(<minecraft:melon>, <liquid:lava> * 100, <minecraft:stick>, <liquid:water> * 100, 10);
// inputStack, inputFluid, outputStack, outputFluid, duration
mods.integrateddynamics.DryingBasin.removeRecipe(<minecraft:melon>, <liquid:lava> * 100, <minecraft:stick>, <liquid:water> * 100, 10);
// outputStack, outputFluid
mods.integrateddynamics.DryingBasin.removeRecipesWithOutput(<minecraft:leather>, null);

// Squeezer
// inputStack, outputStack, outputFluid
mods.integrateddynamics.Squeezer.addRecipe(<minecraft:melon>, <minecraft:stick>, <liquid:water> * 100);
// inputStack, outputStack, outputFluid
mods.integrateddynamics.Squeezer.removeRecipe(<minecraft:melon>, <minecraft:stick>, <liquid:water> * 100);
// outputStack, outputFluid
mods.integrateddynamics.Squeezer.removeRecipesWithOutput(<minecraft:leather>, null);

// MechanicalDryingBasin
// inputStack, inputFluid, outputStack, outputFluid, duration
mods.integrateddynamics.MechanicalDryingBasin.addRecipe(<minecraft:melon>, <liquid:lava> * 100, <minecraft:stick>, <liquid:water> * 100, 10);
// inputStack, inputFluid, outputStack, outputFluid, duration
mods.integrateddynamics.MechanicalDryingBasin.removeRecipe(<minecraft:melon>, <liquid:lava> * 100, <minecraft:stick>, <liquid:water> * 100, 10);
// outputStack, outputFluid
mods.integrateddynamics.MechanicalDryingBasin.removeRecipesWithOutput(<minecraft:leather>, null);

// MechanicalSqueezer
// inputStack, outputStack, outputFluid, duration
mods.integrateddynamics.MechanicalSqueezer.addRecipe(<minecraft:melon>, <minecraft:stick>, <liquid:water> * 100, 10);
// inputStack, outputStack, outputFluid, duration
mods.integrateddynamics.MechanicalSqueezer.removeRecipe(<minecraft:melon>, <minecraft:stick>, <liquid:water> * 100, 10);
// outputStack, outputFluid
mods.integrateddynamics.MechanicalSqueezer.removeRecipesWithOutput(<minecraft:leather>, null);
```