As of Minecraft 1.15, this mod supports JSON-based recipes for all machines.

## Drying Basin

A JSON recipe with `"type": "integrateddynamics:drying_basin"`.

Optional keys:
* `fluid`: A fluid ingredient.
* `item`: An item ingredient.

(either `fluid` or `item` MUST be present)

Required keys:
* `duration`: The number of ticks it takes to produce the output.
* `result`:
  * `fluid`: A fluid ingredient.
  * `item`: An item ingredient.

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