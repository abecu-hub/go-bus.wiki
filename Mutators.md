## Mutators

When configuring messages you can use mutators that will be executed on each send/publish/sendlocal or in case of incoming messages before the handler will be triggered. This enables you to alter the incoming or outgoing message context as you see fit.

```go
mutation := func(ctx *servicebus.OutgoingMessageContext) {
    ctx.Headers["CustomHeader"] = "value"
}

endpoint.Message("UserCreated").
    AsOutgoing().
    Mutate(mutation)
```

You can also use mutators whenever you want to deliver a message e.g.
```go
endpoint.Publish("UserCreated", &UserCreated{
    UserName: "Name",
    Email: "Name@email.com",
}, mutation)
```

A mutation that is declared during delivery can override the mutations declared during the message configuration. 

There are currently 3 pre-defined mutators for outgoing messages:

- mutate.Priority(priority uint8): sets the priority property to the message context. Can be used in combination with RabbitMQ priority queues.
- mutate.Version(version string): sets a header "Version" to declare a message version.
- mutate.Header(key string, value string): sets any custom header with a key/value pair.