To enable message logging for the bus, during configuration call ```.EnableMessageLogging()```. This will write all messages to a logger named JungleQueue.MessageLogger.[Recieve|Publish] at the info level.  
See [[JungleQueue MessageLogger for more details|https://github.com/rfleming71/JungleQueue/wiki/Message-Logging]]

## Sample configuration
```C#
BusBuilder.Create()
    .WithStructureMapObjectBuilder()
    .UsingJsonSerialization()
    .EnableMessageLogging()
    .SetInputQueue("Test_Queue1", RegionEndpoint.USEast1)
    .CreateStartableBus();
```