_Value types_ in Integrated Dynamics indicate types for values, such as _integers_ and _booleans_.

# Creation

All value types must implement the [`IValueType`](http://cyclopsmc.github.io/IntegratedDynamics/index.html?org/cyclops/integrateddynamics/api/evaluate/variable/IValueType.html) interface.

Value types are like blocks in Minecraft. They are only created once, and do not keep state by themselves.
The values (generic type `V`) they refer to _are_ instantiated multiple times.

The easiest way to get started, is by extending from the abstract [`ValueTypeBase`](http://cyclopsmc.github.io/IntegratedDynamics/index.html?org/cyclops/integrateddynamics/core/evaluate/variable/ValueTypeBase.html) class. If you want to use this class, your main mod class *MUST* extend from [`ModBase`](http://cyclopsmc.github.io/CyclopsCore/index.html?org/cyclops/cyclopscore/init/ModBase.html) and you must override `getMod` in your value type to refer to your mod instance.

A simple value type example you can take inspiration from is [`ValueTypeBoolean`](https://github.com/CyclopsMC/IntegratedDynamics/blob/master-1.16/src/main/java/org/cyclops/integrateddynamics/core/evaluate/variable/ValueTypeBoolean.java).
More examples can be found [here](https://github.com/CyclopsMC/IntegratedDynamics/tree/master-1.16/src/main/java/org/cyclops/integrateddynamics/core/evaluate/variable).

# Models and Localization

When extending from `ValueTypeBase`, your assets must be structured as follows:

## Model

Each aspect must have a variable item overlay model defined at the path `assets/<mod-id>/models/valuetype/<valuetype-name>.json`.

In the case of the boolean value type, the file `assets/integrateddynamics/models/assets/valuetype/boolean.json` could contain the following:
```json
{
  "parent": "item/generated",
  "textures": {
    "layer0": "integrateddynamics:valuetype/boolean"
  }
}
```

## Localization

Your language file must contain your part name as `valuetype.<mod-id>.<valuetype-name>`.

For example:
```json
"valuetype.integrateddynamics.boolean": "Boolean",
```