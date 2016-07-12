# Transactions
All messages are processed inside of a transaction scope. If a message handler throws an exception, the transaction is rollback, otherwise it is committed. All handlers must return successfully for the transaction to be committed. Any messages published in the handlers are only published once the transaction has been committed.

# Message Error handlers
Messages that have error'ed out more than the retry count will trigger the fault handler for the message. To handle error'ed messages create a handler and implement the ```IHandleMessageFaults<IMessageType>```.
All failed messages trigger ```IHandleMessageFaults<TransportMessage>```. This handler will be called even if message parsing fails.