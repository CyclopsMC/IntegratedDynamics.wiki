_Parts_ are things that can be attached to Integrated Dynamics cables.
This page gives a brief introduction on how new part types can be created.

# Creation

All parts implement the [`IPartType`](http://cyclopsmc.github.io/IntegratedDynamics/org/cyclops/integrateddynamics/api/part/IPartType.html) interface ([`PartTypeAdapter`](http://cyclopsmc.github.io/IntegratedDynamics/org/cyclops/integrateddynamics/api/part/PartTypeAdapter.html) provides an abstract adapter implementation of this interface).

Part types are like blocks in Minecraft. They are only created once, and do not keep state by themselves. If you want to maintain state, you can make use of [`IPartState`](http://cyclopsmc.github.io/IntegratedDynamics/org/cyclops/integrateddynamics/api/part/IPartState.html) or [`PartStateBase`](http://cyclopsmc.github.io/IntegratedDynamics/org/cyclops/integrateddynamics/core/part/PartStateBase.html).

If you want to create a part that exposes read or write aspects, you can reuse the [`PartTypeReadBase`](http://cyclopsmc.github.io/IntegratedDynamics/org/cyclops/integrateddynamics/core/part/read/PartTypeReadBase.html) and [`PartTypeWriteBase`](http://cyclopsmc.github.io/IntegratedDynamics/org/cyclops/integrateddynamics/core/part/write/PartTypeWriteBase.html) from Integrated Dynamics. In this case, your main mod class *MUST* extend from [`ModBase`](http://cyclopsmc.github.io/CyclopsCore/index.html?org/cyclops/cyclopscore/init/ModBase.html) and you must override `getMod` in your part type to refer to your mod instance.

For example:
```java
public class PartTypeExporterEnergy extends PartTypeWriteBase<PartTypeExporterEnergy, PartStateEmpty<PartTypeExporterEnergy>> {
    public PartTypeExporterEnergy(String name) {
        super(name, new PartRenderPosition(0.25F, 0.25F, 0.375F, 0.375F));
        AspectRegistry.getInstance().register(this, Lists.<IAspect>newArrayList(
                TunnelAspects.Write.Energy.BOOLEAN_EXPORT,
                TunnelAspects.Write.Energy.INTEGER_EXPORT
        ));
    }

    @Override
    public ModBase getMod() {
        return IntegratedTunnels._instance;
    }

    @Override
    protected PartStateEmpty<PartTypeExporterEnergy> constructDefaultState() {
        return new PartStateEmpty<PartTypeExporterEnergy>();
    }
}
```

# Registration

It is recommended to register your part during Forge's `RegistryEvent.NewRegistry` event:

```java
@Mod(Reference.MOD_ID)
public class MyMod {
    public IntegratedTunnels() {
        FMLJavaModLoadingContext.get().getModEventBus().addListener(this::onRegistriesCreate);
    }

    public void onRegistriesCreate(RegistryEvent.NewRegistry event) {
        IPartTypeRegistry registry = IntegratedDynamics._instance.getRegistryManager().getRegistry(IPartTypeRegistry.class);

        registry.register(new PartTypeExporterEnergy("exporter_energy"));
    }
}
```

# Models