To support multiple instances of the bus on the same account, each bus can be named. This is done during the creation of each bus, ``` BusBuilder.Create("Development")...``` This will prefix the topic names and the input queues with the bus name.

## Examples
Given publishing message Message1 and Message2  
```C# 
BusBuilder
    .Create("Development")
    .SetInputQueue("Test_Queue1", RegionEndpoint.USEast1)...
```  
The above code would generate SQS queues with the name Development_Test_Queue1 and Development_Test_Queue1_Dead_Letter
It would also generate two SNS topics names Development_Message1 and Development_Message2.