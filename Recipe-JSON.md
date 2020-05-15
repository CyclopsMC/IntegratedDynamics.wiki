As of Minecraft 1.15, this mod supports JSON-based recipes for all machines.
The following recipe types are available:
* `integrateddynamics:drying_basin`
* `integrateddynamics:squeezer`
* `integrateddynamics:mechanical_drying_basin`
* `integrateddynamics:mechanical_squeezer`

Examples can be found in https://github.com/CyclopsMC/IntegratedDynamics/tree/master-1.15/src/main/resources/data/integrateddynamics/recipes

More details for each recipe type can be found below.

## Drying Basin

A JSON recipe with `"type": "integrateddynamics:drying_basin"`.

Optional keys:
* `fluid`: A fluid ingredient.
* `item`: An item ingredient.

Required keys:
* `duration`: The number of ticks it takes to produce the output.
* `result`:
  * `fluid`: A fluid output.
  * `item`: An item output.

Notes:
* As input, either `fluid` or `item` MUST be present.
* As output either `fluid` or `item` MUST be present.
* `fluid` can only occur in either input or output, not both.

Examples: 
```json
{
  "type": "integrateddynamics:drying_basin",
  "fluid": "integrateddynamics:liquid_chorus",
  "duration": 300,
  "result": {
    "item": "integrateddynamics:crystalized_chorus_block"
  }
}
```
```json
{
  "type": "integrateddynamics:drying_basin",
  "item: "integrateddynamics:hardened_blood",
  "fluid": {
    "fluid": "evilcraft:blood",
    "amount": 250
  },
  "duration": 400,
  "result": {
    "item": {
      "item": "integrateddynamics:hardened_blood",
      "count": 4
    }
  },
  "conditions": [
    {
      "type": "forge:mod_loaded",
      "modid": "evilcraft"
    }
  ]
}
```

## Squeezer

A JSON recipe with `"type": "integrateddynamics:squeezer"`.

Optional keys:
* `result`:
  * `fluid`: A fluid ingredient.

Required keys:
* `item`: The item ingredient.
* `result`:
  * `items`: Items array with optional `chance`.
    * `item`: An item ingredient.

Notes:
* As output either `fluid` or at least one `items` value MUST be present.

Examples: 
```json
{
  "type": "integrateddynamics:squeezer",
  "item": "minecraft:popped_chorus_fruit",
  "result": {
    "fluid": {
      "fluid": "integrateddynamics:liquid_chorus",
      "amount": 125
    }
  }
}
```
```json
{
  "type": "integrateddynamics:squeezer",
  "item": {
    "item": "evilcraft:undead_log",
    "count": 4
  },
  "result": {
    "fluid": {
      "fluid": "evilcraft:blood",
      "amount": 100
    },
    "items": [
      {
        "item": "evilcraft:undead_log",
      },
      {
        "item": {
          "item": "evilcraft:undead_log",
          "count": 4
        },
      },
      {
        "tag": "forge:dusts/gold",
        "chance": 0.75
      }
    ]
  },
  "conditions": [
    {
      "type": "forge:mod_loaded",
      "modid": "evilcraft"
    }
  ]
}
```