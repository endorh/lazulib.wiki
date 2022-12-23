Custom recipe type with id `lazulib:nbt_inheriting_shaped_recipe`, based on [`crafting_shaped`](https://minecraft.fandom.com/wiki/Recipe#crafting_shaped), with support to set and/or inheriting NBT data.

## Inheriting NBT
The ingredient declaration is identical to `crafting_shaped`, except that uppercase letters in the pattern denote NBT source ingredients, while lowercase don't.

## Declaring extra NBT
You may also set some NBT values, without inheriting them, by specifying a `tag` key within the result object, containing JSON NBT data.

## Merging NBT data
NBT in the result tag will always override NBT from ingredients.

If multiple NBT source ingredients are declared, their NBT will be merged.
When merged, the topmost-leftmost source has priority on conflicting keys, except for the anvil penalty tag.

### Anvil penalty
The anvil penalty NBT tag (`RepairCost`) is the only exception to the above rule.
When multiple NBT source ingredients are declared, the result anvil penalty will be their maximum, unless the result tag specifies it, in which case it will be used as specified.

## Allow unknown items
If you set the `allow_unknown_items` to true, your recipe will be loaded even if it contains unknown items as some of the options for an ingredient, as long as each ingredient has one known item.
This can be handy to define optional support for other mods, without needing to declare a separate recipe.

## Example
This is a version of Aerobatic Elytra's crafting recipe using an NBT Inheriting Shaped Recipe.

Aerobatic Elytra's [actual recipe](https://github.com/endorh/aerobatic-elytra/blob/1.19/src/main/resources/data/aerobaticelytra/recipes/aerobatic_elytra_crafting.json) uses its own recipe subtype, which also allows to specify Aerobatic Elytra abilities.
```json
{
  "type": "lazulib:nbt_inheriting_shaped_recipe",
    "_comment0": "Recipe capable of inheriting NBT from its ingredients, and set new NBT data",
    "_comment2": "  Uppercase letters mark NBT sources, which NBT will be merged into the result",
    "_comment3": "  The NBT defined in the result.tag key (similar to command NBT syntax) will override sources NBT",
    "_comment4": "  Otherwise, topmost-leftmost NBT sources have merge priority when setting the same individual value.",
    "_comment5": "    Except for the RepairCost value, for which the highest is taken",

    "_comment6": "  The pattern works the same as in shaped recipes, except that case matters",
  "pattern": [
    "   ",
    "rEr",
    "   "
  ],

    "_comment7": "If 'allow_unknown_items' is set to true, missing items in ingredient lists at",
    "_comment8": "runtime will be forgiven, as long as at least one ingredient remains known",
    "_comment9": "This is useful for mod integration",
  "allow_unknown_items": true,
  "key": {
    "E": [
      {
        "_comment": "This is the only NBT source ingredient for this recipe (it uses capital E)",
        "item": "minecraft:elytra"
      }, {
        "_comment0": "More than one item may be specified in the recipe",
        "_comment1": "Since 'allow_unknown_items' is true, if 'customizableelytra' is",
        "_comment2": "not loaded when loading the recipe, this item will be ignored silently",
        "item": "customizableelytra:customizable_elytra"
      }
    ],
    "r": {
      "item": "minecraft:firework_rocket"
    }
  },

  "result": {
    "item": "aerobaticelytra:aerobatic_elytra",

      "_comment0": "Any NBT in the 'tag' key has priority over NBT from ingredients",
    "tag": {
      "display": {
        "Name": "Aerobatic Elytra",
        "color": "blue"
      }
    }
  }
}
```