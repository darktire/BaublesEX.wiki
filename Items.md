## Description
- your items_json files should be located in `your_minecraft_folder/config/baubles/*`
- edit the cfg option `itemsjson` to set the files you want to load in your game

## Format

```json
{
  "name for the block": {
    "content": [
      "modid:item0:meta:{nbt}",
      "modid:item1:meta:{nbt}"
    ],
    "types": [
      "baubles:body",
      "baubles:elytra"
    ],
    "modules": [
        "name of the module",
        {
//            anonymous module
        }
    ],
    "addition": [
        "remove",
        "api#xxx"
    ]
  }
}
```

## Example

Set baubles' types:
```json
{
    "items": {
        "content": [
            "minecraft:elytra",
            "baubles:tire"
        ],
        "types": [
            "baubles:body",
            "baubles:trinket"
        ]
    }
}
```

Set a complex item as a bauble:
```json
{
  "sword": {
    "content": "minecraft:diamond_sword:0:{ench:[{lvl:5S,id:16S}]}",
    "types": "baubles:trinket"
  }
}
```

Make an item not a bauble:
```json
{
  "unused": {
    "content": "minecraft:elytra",
    "addition": "remove"
  }
}
```