# Message Logging
To enable message logging for the bus, during configuration call ```.EnableMessageLogging()```. This will write all messages to a logger named JungleBus.MessageLogger.[Recieve|Publish] at the info level.

## Sample configuration
```
BusBuilder.Create()
.WithStructureMapObjectBuilder()
.UsingJsonSerialization()
.EnableMessageLogging()
.SetInputQueue("Test_Queue1", RegionEndpoint.USEast1)
.CreateStartableBus();
```