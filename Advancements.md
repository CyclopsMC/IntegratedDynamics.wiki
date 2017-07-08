As of Minecraft 1.12, this mod introduces certain advancement criteria types. These can be used to define custom advancements that are triggered on custom events.

More criteria types can be found on the [Cyclops Core wiki](https://github.com/CyclopsMC/CyclopsCore/wiki/Advancements).

## Network Initialized

* JSON Key: `integrateddynamics:network_initialized`
* JSON Value: `min_cables`
* Trigger: When a player initializes a network by placing a cable.
Example: 
```
{
...
  "criteria": {
    "criteria_0": {
      "trigger": "integrateddynamics:network_initialized",
      "conditions": {
        "min_cables": 10
      }
    }
  }
}
```

## Part Reader Aspect

* JSON Key: `integrateddynamics:part_reader_aspect`
* JSON Value: `parttype` and `aspect` (both are optional)
* Trigger: When a part reader aspect is set.
Example: 
```
{
...
  "criteria": {
    "criteria_0": {
      "trigger": "integrateddynamics:part_reader_aspect",
      "conditions": {
        "parttype": "redstone_reader",
        "aspect": "aspect.aspects.integrateddynamics.read.integer.redstone.value.name"
      }
    }
  }
}
```

## Part Variable-Driven

* JSON Key: `integrateddynamics:part_variable_driven`
* JSON Value: `parttype` and `variable` (both are optional)
* Trigger: When a variable-driven part (such as a display panel) value is changed.
Example: 
```
{
...
  "criteria": {
    "criteria_0": {
      "trigger": "integrateddynamics:part_variable_driven",
      "conditions": {
        "parttype": "display_panel",
        "variable": {
          "type": "aspect",
          "aspect": "aspect.aspects.integrateddynamics.read.integer.redstone.value.name"
        }
      }
    }
  }
}
```

Variable predicates can declare the value type and value, as follows:
```
...
        "variable": {
          "valuetype": "valuetype.valuetypes.integrateddynamics.integer.name",
          "value": "10"
        }
...
```

Some value types can have more complex values, such as the following:
```
...
          "valuetype": "valuetype.valuetypes.integrateddynamics.itemstack.name",
          "value": {
            "item": "minecraft:stone_pickaxe"
          }
...
```
```
...
          "valuetype": "valuetype.valuetypes.integrateddynamics.entity.name",
          "value": {
            "entity_class": "net.minecraft.entity.monster.EntityCreeper"
          }
...
```

All variable predicates can refer to different variable types, such as the following.

### Aspect
A variable that was created from a writer part's aspect.
```
...
        "variable": {
          "type": "aspect",
          "aspect": "aspect.aspects.integrateddynamics.read.integer.redstone.value.name"
        }
...
```

### Operator
A variable that contains an operator value.
```
...
        "variable": {
          "type": "operator",
          "operator": "operator.operators.integrateddynamics.arithmetic.addition.name",
          "input": {
            "0": {
              "valuetype": "valuetype.valuetypes.integrateddynamics.integer.name",
              "value": "1"
            },
            "1": {
              "valuetype": "valuetype.valuetypes.integrateddynamics.integer.name",
              "value": "2"
            }
          }
        }
...
```

### Raw value
A variable that contains a raw value.
```
...
        "variable": {
          "type": "valuetype"
        }
...
```

## Part Writer Aspect

* JSON Key: `integrateddynamics:part_writer_aspect`
* JSON Value: `parttype` and `aspect` (both are optional)
* Trigger: When a part writer aspect is set.
Example: 
```
{
...
  "criteria": {
    "criteria_0": {
      "trigger": "integrateddynamics:part_writer_aspect",
      "conditions": {
        "parttype": "redstone_writer",
        "aspect": "aspect.aspects.integrateddynamics.write.integer.redstone.name",
        "variable": {
          "type": "aspect",
          "aspect": "aspect.aspects.integrateddynamics.read.integer.redstone.value.name",
          "valuetype": "valuetype.valuetypes.integrateddynamics.integer.name",
          "value": "15"
        }
      }
    }
  }
}
```

## Variable Created

* JSON Key: `integrateddynamics:variable_created`
* JSON Value: `block` and `variable_facade` (both are optional)
* Trigger: When a new variable is created.
Example: 
```
{
...
  "criteria": {
    "criteria_0": {
      "trigger": "integrateddynamics:variable_created",
      "conditions": {
        "block": "integrateddynamics:logic_programmer",
        "variable_facade": {
          "type": "valuetype",
          "valuetype": "valuetype.valuetypes.integrateddynamics.integer.name"
        }
      }
    }
  }
}
```