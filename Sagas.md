A saga is a sequence of local transactions that is used for business transactions that span multiple services. For a more in-depth explanation, have a look at [Sagas](https://microservices.io/patterns/data/saga.html) by Chris Richardson. 

Sagas are natively integrated in go-bus and can be enabled by declaring a saga store for the endpoint like so:

```go
sagaStore = saga.CreateMongoStore(createMongoClient(), "busdb", "sagas")

endpoint := servicebus.Create("awesomeService", rmq, servicebus.UseSagas(sagaStore))
```
*go-bus* currently only comes with a MongoDB implementation as a saga store but can easily be extended by using the the _saga.Store_ interface.

A saga can be started by configuring a *StartSaga* on an incoming message configuration and receiving a message of the given type.

```go
endpoint.Message("CreateUser").
    AsIncoming().
    Handle(createUserHandler).
    StartSaga("MySaga")
```

This tells the service bus endpoint to create a saga of the type *MySaga* whenever a *CreateUser* message is received and the combination of CorrelationID and saga type does not already exist.

You can access the saga by requesting it from the saga store in a message handler context:

```go
func createUserHandler(ctx *servicebus.IncomingMessageContext) {
    saga, err := ctx.RequestSaga("MySaga")
    if err != nil {
        ctx.Retry()
    }
    ...

}
```

Requesting a saga will put a transaction lock on the entity in the database to prevent parallel access to the saga and state inconsistencies. If another handler already requested the saga and hasn't released it yet, the function will return an error. After requesting a saga you can read or write from/to its state.

```go
func createUserHandler(ctx *servicebus.IncomingMessageContext) {
    saga, err := ctx.RequestSaga("MySaga")
    if err != nil {
        ctx.Retry()
    }
    
    saga.State["MyData"] = []string {"Some", "New", "Data"}
    
    saga.Save()
    saga.Done()
    
    ctx.Ack()
}
```
Calling .Save() will save the state change to the saga request session, but ultimately does not store the data in the saga store. You have to call .Done() in order to commit all changes done to the saga state and to release the transaction lock from the saga.

A saga needs to be completed when it has gathered all the data needed. You can complete a saga simply by using .Complete()

```go
func createUserHandler(ctx *servicebus.IncomingMessageContext) {
    saga, err := ctx.RequestSaga("MySaga")
    if err != nil {
        ctx.Retry()
    }
    
    saga.State["MyData"] = []string {"Some", "New", "Data"}
    
    saga.Save()	

    if saga.State["MyData"] != nil && saga.State["MyOtherData"] != nil {
        saga.Complete()
        ctx.Publish("MyDataCompleted", &MyDataCompleted{})
    }

    saga.Done()
    ctx.Ack()
}
```