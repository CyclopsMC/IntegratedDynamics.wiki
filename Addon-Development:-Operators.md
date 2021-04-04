_Operators_ in Integrated Dynamics are used to transform one or more values into a new value.
These operators can be used from the Logic Programmer.

# Creation

All operators implement the [`IOperator`](http://cyclopsmc.github.io/IntegratedDynamics/index.html?org/cyclops/integrateddynamics/api/evaluate/operator/IOperator.html) interface.

Operator types are like blocks in Minecraft. They are only created once, and do not keep state by themselves.

## Builder

The easiest way to create a new operator is by using the [`OperatorBuilder`](http://cyclopsmc.github.io/IntegratedDynamics/index.html?org/cyclops/integrateddynamics/core/evaluate/build/OperatorBuilder.html).
If you want to use this builder, your main mod class *MUST* extend from [`ModBase`](http://cyclopsmc.github.io/CyclopsCore/index.html?org/cyclops/cyclopscore/init/ModBase.html).

It is recommended to build your operators during Forge's `RegistryEvent.NewRegistry` event.

The following shows an example of the builder usage:
```java
@Mod(Reference.MOD_ID)
public class MyMod {
    public MyMod() {
        FMLJavaModLoadingContext.get().getModEventBus().addListener(this::onRegistriesCreate);
    }

    public void onRegistriesCreate(RegistryEvent.NewRegistry event) {
      IOperatorRegistry registry = IntegratedDynamics._instance.getRegistryManager().getRegistry(IOperatorRegistry.class);

      registry.register(OperatorBuilder
            .forType(ValueTypes.CATEGORY_NUMBER)
            .inputTypes(2, ValueTypes.CATEGORY_NUMBER)
            .renderPattern(IConfigRenderPattern.INFIX)
            .symbol("+")
            .operatorName("addition")
            .function(variables -> ValueTypes.CATEGORY_NUMBER.add(variables.getVariables()[0], variables.getVariables()[1]))
            .build())
    }
}
```

The builder itself is immutable, which means that you can save and reuse intermediary builder results, in case you want to create multiple similar operators.

More extensive examples can be found in [`Operators`](https://github.com/CyclopsMC/IntegratedDynamics/blob/master-1.16/src/main/java/org/cyclops/integrateddynamics/core/evaluate/operator/Operators.java). Reusable intermediary builders can be found in [`OperatorBuilders`](https://github.com/CyclopsMC/IntegratedDynamics/blob/master-1.16/src/main/java/org/cyclops/integrateddynamics/core/evaluate/OperatorBuilders.java).

## Class extension

Alternatively, if you want to create a new aspect without the builder, you can reuse the [`OperatorBase`](http://cyclopsmc.github.io/IntegratedDynamics/index.html?org/cyclops/integrateddynamics/core/evaluate/operator/OperatorBase.html) from Integrated Dynamics. In this case, your main mod class *MUST* extend from [`ModBase`](http://cyclopsmc.github.io/CyclopsCore/index.html?org/cyclops/cyclopscore/init/ModBase.html) and you must override `getMod` in your part type to refer to your mod instance.

# Localization

When using the `OperatorBuilder`, your language file must contain your part name as `operator.<mod-id>.<operator-name>`.

For example:
```json
"operator.integrateddynamics.addition": "Addition",
```