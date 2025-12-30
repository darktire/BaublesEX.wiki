# Json Helper:
## Description
- `items_data.json` & `types_data.json` are default files. they will be automatically created when starting the game
- you can set the files used for baubles' items or types in `baubles.cfg`
- use the command `/baubles dump` to write all your currently loaded bauble items & bauble types into `items_dump.json` & `types_dump.json` respectively
- all of these `.json` files should be located in `your_minecraft_folder/config/baubles/*`

## Format
### items_data.json:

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
    "addition": "remove"
  }
}
```

### types_data.json:

```json
{
  "baubles:elytra": {
    "name": "elytra",
    "amount": 1,
    "priority": 5,
    "parent": [
      "baubles:body"
    ]
  }
}
```
You can use the resource pack to add textures and i18n names.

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

Create a new type:
```json
{
  "baubles:elytra": {
    "name": "elytra",
    "amount": 1,
    "priority": 5,
    "parent": [
      "baubles:body"
    ]
  }
}
```

---

## Old Format
### items_data.json:

To set bauble's type/types:
```json
{
  "minecraft:elytra": {
    "types": [
      "baubles:body",
      "baubles:elytra"
    ]
  }
}
```

To make an item not a bauble:
```json
{
  "minecraft:elytra": {
    "addition": "remove"
  }
}
```

### types_data.json:

To set a new type:
```json
{
  "baubles:elytra": {
    "name": "elytra",
    "amount": 1,
    "priority": 5,
    "parent": [
      "baubles:body"
    ]
  }
}
```