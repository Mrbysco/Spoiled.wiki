##  Importing the package
To start adding/removing Spoiling you should import: <br />
```import mods.spoiled.SpoilingManager;```

## Adding Spoiling
The syntax for adding spoiling would is the following: <br />
``spoiling.addSpoiling(String name, IIngredient originalFood, IItemStack resultStack, int spoilTime`` <br />
An example would be: <br />
``spoiling.addSpoiling("dirt_to_diamond", <item:minecraft:dirt>, <item:minecraft:diamond_block>, 120)`` (Which would register the example variable above) <br /><br />
The syntax for adding spoiling to every food item from a mod is the following:<br />
``ChangeSpoiling.addModSpoiling(String mod_id, IItemStack spoilStack, int spoilTime);`` (Syntax) <br />
An example would be: <br />
``spoiling.addModSpoiling("simplefarming", <item:minecraft:rotten_flesh>, 120);`` (An example that will add spoiling to all food items from simplefarming) (turning them into rotten flesh when spoiled) <br />
<br />
There are multiple syntaxes for removing spoiling: <br />
``spoiling.removeByName(String recipeName);`` (Which would remove the spoiling known by the recipeName) <br />
``spoiling.removeRecipeByInput(IItemStack input);`` (Which would remove the spoiling if the input contains the given IItemStack) <br />
``spoiling.removeRecipe(IIngredient output);`` (Which would remove the spoiling based on the output matching the IIngredient. If wanted)  <br />
``spoiling.removeAll();`` (Which would remove all spoiling)  <br />

## Example script
An example script that makes dirt spoil into diamond blocks after 12 seconds can be found [Here](https://pastebin.com/5jCyMfNH)