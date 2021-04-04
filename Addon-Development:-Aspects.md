_Aspects_ in Integrated Dynamics are responsible for _reading_ values to a variable or _writing_ to an external process based on a variable's value.
Aspects are mainly used in reader and writer parts.

# Creation

All aspects implement the [`IAspect`](http://cyclopsmc.github.io/IntegratedDynamics/index.html?org/cyclops/integrateddynamics/api/part/aspect/IAspect.html) interface, with [`IAspectRead`](http://cyclopsmc.github.io/IntegratedDynamics/org/cyclops/integrateddynamics/api/part/aspect/IAspectRead.html) and [`IAspectWrite`](http://cyclopsmc.github.io/IntegratedDynamics/org/cyclops/integrateddynamics/api/part/aspect/IAspectWrite.html) corresponding to respectively read and write aspects.

Aspect types are like blocks in Minecraft. They are only created once, and do not keep state by themselves.

## Builder

The easiest way to create a new aspect is by using the [`AspectBuilder`](http://cyclopsmc.github.io/IntegratedDynamics/index.html?org/cyclops/integrateddynamics/core/part/aspect/build/AspectBuilder.html).
If you want to use this builder, your main mod class *MUST* extend from [`ModBase`](http://cyclopsmc.github.io/CyclopsCore/index.html?org/cyclops/cyclopscore/init/ModBase.html) and you must override `getMod` in your part type to refer to your mod instance.

This builder also takes care of aspect registration.

It is recommended to build your aspects part during Forge's `RegistryEvent.NewRegistry` event.

The following shows an example of the builder usage:
```java
@Mod(Reference.MOD_ID)
public class MyMod {
    public MyMod() {
        FMLJavaModLoadingContext.get().getModEventBus().addListener(this::onRegistriesCreate);
    }

    public void onRegistriesCreate(RegistryEvent.NewRegistry event) {
      AspectBuilder
        .forReadType(ValueTypes.BOOLEAN)
        .byMod(IntegratedDynamics._instance)
        .handle(dimPos -> dimPos.getWorld(true).getBlockState(dimPos.getBlockPos()).getBlock() != Blocks.AIR)
        .handle(ValueTypeBoolean.ValueBoolean::of, "block")
        .buildRead();
    }
}
```

The builder itself is immutable, which means that you can save and reuse intermediary builder results, in case you want to create multiple similar aspects.

More extensive examples can be found in [`Aspects`](https://github.com/CyclopsMC/IntegratedDynamics/blob/master-1.16/src/main/java/org/cyclops/integrateddynamics/part/aspect/Aspects.java). Reusable intermediary builders can be found in [`AspectReadBuilders`](https://github.com/CyclopsMC/IntegratedDynamics/blob/master-1.16/src/main/java/org/cyclops/integrateddynamics/part/aspect/read/AspectReadBuilders.java) and [`AspectWriteBuilders`](https://github.com/CyclopsMC/IntegratedDynamics/blob/master-1.16/src/main/java/org/cyclops/integrateddynamics/part/aspect/write/AspectWriteBuilders.java).

## Class extension

Alternatively, if you want to create a new aspect without the builder, you can reuse the [`AspectReadBase`](http://cyclopsmc.github.io/IntegratedDynamics/org/cyclops/integrateddynamics/part/aspect/read/AspectReadBase.html) and [`AspectWriteBase`](http://cyclopsmc.github.io/IntegratedDynamics/org/cyclops/integrateddynamics/part/aspect/write/AspectWriteBase.html) from Integrated Dynamics. In this case, your main mod class *MUST* extend from [`ModBase`](http://cyclopsmc.github.io/CyclopsCore/index.html?org/cyclops/cyclopscore/init/ModBase.html) and you must override `getMod` in your part type to refer to your mod instance.

# Models and Localization

When using the `AspectBuilder`, your assets must be structured as follows:

## Model

Each aspect must have a variable item overlay model defined at the path `assets/<mod-id>/models/assets/<read-or-write>/<value-name>/<aspect-name>.json`.

In the case of the aspect we built in the example above, the file `assets/integrateddynamics/models/assets/read/boolean/block.json` could contain the following:
```json
{
  "parent": "item/generated",
  "textures": {
    "layer0": "integrateddynamics:aspect/read/boolean/block/block"
  }
}
```

## Localization

Your language file must contain your part name as `aspect.<mod-id>.<read-or-write>.<value-name>.<aspect-name>`.

For example:
```json
"aspect.integrateddynamics.read.boolean.block": "Has Block",
```