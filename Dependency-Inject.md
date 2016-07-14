All the handlers and error handlers are built out using an object builder. This builder implements the interface ```IObjectBuilder```. By default, JungleBus ships using a StructureMap builder.

# StructureMap
To use the default builder, during the configuration of the bus, call ```.WithStructureMapObjectBuilder()```. This extension method is also overloaded to support passing in your own container.
```C#
return BusBuilder.Create().WithStructureMapObjectBuilder()... // Create a private container
IContainer container = new Container();
return BusBuilder.Create().WithStructureMapObjectBuilder(container )... // Build using the passed in container
```

# Implementing your own builder
To use a different builder, such as Ninject. You need to create a class that implements the ```IObjectBuilder``` interface. Once this is built, you can use a method like the following to set it.
```C#
public static IConfigureMessageSerializer WithObjectBuilder(this IConfigureObjectBuilder configuration)
{
    configuration.ObjectBuilder = new CreateYourBuilder();
    return configuration as IConfigureMessageSerializer;
}
```