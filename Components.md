Components are basic building blocks in flow-based programming. A component is a single entity with a single purpose that processes incoming data and passes the results down the stream.

In GoFlow a component is a struct that contains at least one input port (receive-only channel) and flow.Component prototype:

```go
type SimpleComponent struct {
	flow.Component
	In   <-chan PacketType
}
```