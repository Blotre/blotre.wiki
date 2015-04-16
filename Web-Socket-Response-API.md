The web socket send/receive API is roughly the equivalent of the REST API, but over a web socket connected. Each client message will produce a single response message. 

For realtime event notifications, see the [web socket based subscription API](subscriptions). The subscription API and the send/receive API can operate over the same socket.

# Streams

#### `GetStatus`
```
{
    "type": "GetStatus",
    "of": STREAM_URL
}
```

Gets the current status of a stream.

```
SEND { "type": "GetStatus", "of": "user1/stream" }

RECIEVE {

}
```