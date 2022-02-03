**Stone types** are custom data types used to replace blocks in world. They are stored as json files within a data pack in the path `data/<namespace>/uedata/stone_types`. It can also be nested inside other json objects that require a stone type.

## JSON format
The stone type json object contains the following entries.

* **base**: The block/blockstate to use  
  replaces `unearthed:replacable`.

* **cobble** : The block/blockstate to use  
  replaces cobblestone.

* **dirt** : The block/blockstate to use  
  replaces `unearthed:replaceable_dirt`.

* **grass** : The block/blockstate to use  
  replaces `unearthed:replaceable_grass`.

* **ores** : A map of block ids to block/blockstates

  * **\<block id\>** : The block/blockstate to replace \<block id\> with.

All entries except *base* are optional and can be omitted. Be aware that if an error occurs while decoding these optional values, it will be ignored!

A block/blockstate can either be a namespaced ID of a block (ex: `minecraft:dirt`) or a blockstate json object.
<details><summary>BLOCK STATE JSON FORMAT</summary>

* **Name**: The namespaced ID of the block to use.

* **Properties**: Block properties. All properties for the block need to be present  
  * **\<state\>**: Block property key-value pair.
</details>

## Example

```
{
  "base": "unearthed:rhyolite",
  "dirt": "unearthed:rhyolite_regolith",
  "grass": "unearthed:rhyolite_grassy_regolith",
  "ores": {
    "minecraft:iron_ore": "unearthed:rhyolite_iron_ore",
    "minecraft:coal_ore": "unearthed:rhyolite_coal_ore",
    "minecraft:copper_ore": "unearthed:rhyolite_copper_ore",
    "minecraft:gold_ore": "unearthed:rhyolite_gold_ore",
    "minecraft:lapis_ore": "unearthed:rhyolite_lapis_ore",
    "minecraft:redstone_ore": "unearthed:rhyolite_redstone_ore",
    "minecraft:diamond_ore": "unearthed:rhyolite_diamond_ore",
    "minecraft:emerald_ore": "unearthed:rhyolite_emerald_ore",
    "minecraft:gravel": {
      "Name" : "unearthed:schist",
      "Properties" : {
        "axis" : "x"
      }
    }
  }
}
```
The gravel entry in ores was added to show how to use a blockstate json to specify a block with a certain property. 

