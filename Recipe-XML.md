**Note: The Recipe XML system has been deprecated since Minecraft 1.14 in favor of Vanilla recipe JSON files**

From the moment this mod is loaded, a folder ``integrateddynamics`` will be checked in the config folder.
You can place any ``*.xml`` inside this folder. You can choose your own folder hierarchy inside this folder, so ``integrateddynamics/folder1/folder2/recipes.xml`` will also be loaded.

This system suppport different types of recipes, below you can find a list together with an example file.
* [Shaped crafting](https://github.com/CyclopsMC/IntegratedDynamics/blob/master-1.9/src/main/resources/assets/integrateddynamics/recipes/shaped.xml)
* [Shapeless crafting](https://github.com/CyclopsMC/IntegratedDynamics/blob/master-1.9/src/main/resources/assets/integrateddynamics/recipes/shapeless.xml)
* [Squeezer recipes](https://github.com/CyclopsMC/IntegratedDynamics/blob/master-1.9/src/main/resources/assets/integrateddynamics/recipes/squeezer.xml)
* [Squeezer convenience recipes](https://github.com/CyclopsMC/IntegratedDynamics/blob/master-1.9/src/main/resources/assets/integrateddynamics/recipes/squeezer_convenience.xml)
* [Squeezer ores recipes](https://github.com/CyclopsMC/IntegratedDynamics/blob/master-1.9/src/main/resources/assets/integrateddynamics/recipes/squeezer_ores.xml)
* [Drying Basin Recipes](https://github.com/CyclopsMC/IntegratedDynamics/blob/master-1.9/src/main/resources/assets/integrateddynamics/recipes/dryingbasin.xml)
* [Drying Basin convenience Recipes](https://github.com/CyclopsMC/IntegratedDynamics/blob/master-1.9/src/main/resources/assets/integrateddynamics/recipes/dryingbasin_convenience.xml)

If you want to change one or more of the existing recipes, you can do so by _overriding_ a recipes file.
To do this, you will first have to determine where the recipe you want to change is located.
You can do this by looking for the file that contains the recipe: https://github.com/CyclopsMC/IntegratedDynamics/tree/master-1.9/src/main/resources/assets/integrateddynamics/recipes/
Next, you have to _copy_ that xml file and place it inside of the ``integrateddynamics/_override`` configuration folder.
This file will override the built-in recipes for that file.
This means, that you now can change or remove built-in recipes.

Feel free to open an issue or contact the developers if you require more information about this.