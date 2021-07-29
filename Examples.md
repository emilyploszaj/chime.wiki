
### Boiling Water Bucket
This example makes the water bucket change to a separate texture that is "boiling" when the player is inside a dimension where placing the water bucket will cause it to instantly evaporate. It references the `example:item/boiling_water_bucket` model, which is a simple model that refers to a texture and is not included for brevity.
```json
{
  "parent": "minecraft:item/generated",
  "textures": {
    "layer0": "minecraft:item/water_bucket"
  },
  "overrides": [
    {
      "predicate": {
        "dimension": {
          "ultrawarm": true
        }
      },
      "model": "example:item/boiling_water_bucket"
    }
  ]
}
```

### Arrow Bunch
This example makes the arrow item appear to have more arrows as the count of the stack size grows (similar to how item stacks grow in size as more are added). It references the `example:item/arrow_two`, `example:item/arrow_three`, `example:item/arrow_four`, and `example:item/arrow_five` models, which are simple models that refer to a texture and are not included for brevity.
```json
{
  "parent": "minecraft:item/generated",
  "textures": {
    "layer0": "minecraft:item/arrow"
  },
  "overrides": [
    {
      "predicate": {
        "count": "[6..12)"
      },
      "model": "example:item/arrow_two"
    },
    {
      "predicate": {
        "count": "[12..24)"
      },
      "model": "example:item/arrow_three"
    },
    {
      "predicate": {
        "count": "[24..48)"
      },
      "model": "example:item/arrow_four"
    },
    {
      "predicate": {
        "count": ">=48"
      },
      "model": "example:item/arrow_five"
    }
  ]
}
```

### Flaming Diamond Sword
This example makes the diamond sword use a "flaming" texture when it is enchanted with any level of fire aspect, or is named a series of 3 or more numbers (as an example for name-based regex matching). It references the `example:item/flaming_diamond_sword` model, which is a simple model that refers to a texture and is not included for brevity.
```json
{
  "parent": "minecraft:item/handheld",
  "textures": {
    "layer0": "minecraft:item/diamond_sword"
  },
  "overrides": [
    {
      "predicate": {
        "name": "[0-9]{3,}"
      },
      "model": "example:item/flaming_diamond_sword"
    },
    {
      "predicate": {
        "nbt": {
          "Enchantments": [
            {
              "id": "minecraft:fire_aspect"
            }
          ]
        }
      },
      "model": "example:item/flaming_diamond_sword"
    }
  ]
}
```

### Breeding Wheat
This example makes wheat show hearts when the player holding the wheat is looking at a cow, and the stack is in one of the player's hands. It references the `example:item/breeding_wheat` model, which is a simple model that refers to a texture and is not included for brevity.
```json
{
  "parent": "minecraft:item/generated",
  "textures": {
    "layer0": "minecraft:item/wheat"
  },
  "overrides": [
    {
      "predicate": {
        "entity": {
          "hand": "either",
          "target_entity": {
            "id": "minecraft:cow",
            "nbt": {
              "Age": "0..1",
              "InLove": 0
            }
          }
        }
      },
      "model": "example:item/breeding_wheat"
    }
  ]
}
```

### Armor Override
This example makes leather armor appear as gold armor if named `Gold`, placed at `assets/minecraft/overrides/armor/leather_layer_1_overlay.json` (a more competent example would make the overlay blank and replace the base layer instead).
```json
{
  "overrides": [
    {
      "predicate": {
        "name": "Gold"
      },
      "texture": "textures/models/armor/gold_layer_1"
    }
  ]
}
```

### Optional/Layerable Override
This example makes a diamond sword appear like a wooden sword if named `Wood`, without replacing the base model, placed at `assets/minecraft/overrides/item/diamond_sword.json`
```json
{
  "overrides": [
    {
      "predicate": {
        "name": "Wood"
      },
      "model": "item/wooden_sword"
    }
  ]
}
```