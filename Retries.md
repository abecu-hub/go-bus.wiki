Dealing with microservices means dealing with many uncertainties. One of these uncertainties is the availabilty of network and infrastructure. go-bus can help you with these availability issues by providing a built-in retry mechanism on outgoing messages. You can configure retry policies for every message type like so:

```go
endpoint.Message(CreateUserMessage).
    AsOutgoing().
    Retry(10, retrypolicy.Backoff(2*time.Second))
```

The first parameter declares how many retries you want to allow. The second parameter defines the retry policy, which basically dictates the behavior. There are currently two basic policies:

- Simple -> Waits for the given duration until the next retry.
- Backoff -> Multiplies the retry count with the given backoff duration to gradually reduce the retry frequency.

Of course you may define your custom policy by using the RetryPolicy type which requires you to return a function with the following head

```go
func(retryCount int, retry func() error) error
```

`retryCount` stands for the current iteration of successive retries and calling `retry` actually executes the retry.

As an example, the `Simple` retry policy currently looks like this:

```go
func Simple(duration time.Duration) servicebus.RetryPolicy {
	return func(retryCount int, retry func() error) error {
		time.Sleep(duration)
		return retry()
	}
}
```