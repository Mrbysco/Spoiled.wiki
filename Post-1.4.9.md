##  Importing the package
To start adding/removing Spoiling you should import: <br />
```import mods.spoiled.SpoilingManager;```
And create a variable of the IRecipeManager: <br />
```var spoilManager = <recipetype:spoiled:spoil_recipe>;```

## Adding Spoiling
The syntax for adding spoiling would is the following: <br />
``spoilManager.addSpoiling(String name, IIngredient originalFood, IItemStack resultStack, int spoilTime`` <br />
An example would be: <br />
``spoilManager.addSpoiling("dirt_to_diamond", <item:minecraft:dirt>, <item:minecraft:diamond_block>, 120)`` (Which would register the example variable above) <br /><br />
The syntax for adding spoiling to every food item from a mod is the following:<br />
``spoilManager.addModSpoiling(String mod_id, IItemStack spoilStack, int spoilTime);`` (Syntax) <br />
An example would be: <br />
``spoilManager.addModSpoiling("simplefarming", <item:minecraft:rotten_flesh>, 120);`` (An example that will add spoiling to all food items from simplefarming) (turning them into rotten flesh when spoiled) <br />
<br />
There are multiple syntaxes for removing spoiling: <br />
``spoilManager.removeRecipeByInput(IItemStack input);`` (1.16 only) (Which would remove the spoiling if the input contains the given IItemStack) <br />

``spoilManager.removeByName(String recipeName);`` (Which would remove the spoiling known by the recipeName) <br />
``spoilManager.removeByInput(IItemStack input);`` (Which would remove the spoiling if the input contains the given IItemStack) <br />
``spoilManager.remove(IIngredient output);`` (Which would remove the spoiling based on the output matching the IIngredient. If wanted)  <br />
``spoilManager.removeAll();`` (Which would remove all spoiling)  <br />

## Remove item after spoilage
If you want the item to disappear after spoiling you need to set the result stack to `<item:minecraft:air>`

## Example script
An example script that makes dirt spoil into diamond blocks after 12 tries can be found [Here](https://gist.github.com/Mrbysco/c484df38b2a712b82dc67eaccb57aa8d)