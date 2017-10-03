Inbound message processing is primarily handled by JungleQueue. See [[Inbound message processing|https://github.com/rfleming71/JungleQueue/wiki/Inbound-message-processing]] for more details beyond what this page supplies.

### Dependency Injection
If you are using an ObjectBuilder that supports dependency injection, the bus will supply the following object to all message handlers and message fault handlers.  
**ILog** - Log for the message handler [[See Logging for more details|Logging]]  
**IBus** - Instance of the JungleBus TransactionalBus  
**IQueue** - Instance of the JungleQueue TransactionQueue  

### Error Handling
[[See Message Error Handling|Message-Error-Handling]]