The Blot're web service based API allows subscribing to realtime stream events. Many REST type API calls can also be made over the socket API.

# Subscriptions
Subscriptions allow your app to receive updates from Blot're when a stream is changed.

## Messages

#### `Subscribe`
```
{
    "type": "Subscribe",
    "to": [STREAM_URLS...] 
}
```

Subscribe to events on one or more streams. This includes status updates, child add, and child remove events.

Subscriptions noop if the requested stream does not exist or if a subscription to the stream already exists. Subscriptions are not ref counted internally.

Each socket is limited to **256** active subscriptions.

#### `Unsubscribe`
```
{
    "type": "Unsubscribe",
    "to": [STREAM_URLS...] 
}
```

Unsubscribe from events on one or more streams.

Because subscriptions are not ref counted, `Unsubscribe` stops all updates, even if `Subscribe` was called multiple times for a stream.

#### `SubscribeCollection`
```
{
    "type": "Subscribe",
    "to": STREAM_URL 
}
```

Subscribes to child collection events on a stream. This includes child add and child remove events, as well as all child status change events. The stream's own status change events are not part of this stream.

Follows the same rules as `Subscribe`.

Each socket is limited to **8** active collection subscriptions.

#### `UnsubscribeCollection`
```
{
    "type": "Subscribe",
    "to": STREAM_URL 
}
```

Unsubscribes from child collection events on a stream.

Follows the same rules as `Unsubscribe`

### Events

#### `StatusUpdated`
```
{
    "type": "StatusUpdate",
    "from": STREAM_URI,
    "status": STATUS,
    ?"source": SOURCE_COLLECTION_URI
}
```

The status of stream `from` has changed.

```
{
  "type": "StatusUpdate",
  "from": "user1/child1",
  "status": {
    "color": "#0000ff",
    "created": 1429160419760,
    "poster": "552f24f33004785713de674e"
  },
  "source": null
}
```

#### `ChildAdded`
```
{
    "type": "ChildAdded",
    "from": STREAM_URI,
    "child": ADDED_CHILD,
    ?"source": SOURCE_COLLECTION_URI
}
```

`child` was added as a child of `STREAM_URI`.

```
{
  "type": "ChildAdded",
  "from": "user1",
  "child": {
    "id": "552f5caa3004ce448e1e19a2",
    "name": "interesting_stream",
    "uri": "user2/interesting_stream",
    "created": 1429167274609,
    "updated": 1429167274609,
    "status": {
      "color": "#aaaaaa",
      "created": 1429167274609,
      "poster": "552f24f33004785713de674e"
    },
    "owner": "552f24f33004785713de674e"
  },
  "source": null
}
```

#### `ChildRemoved`
```
{
    "type": "ChildAdded",
    "from": STREAM_URI,
    "child": ADDED_CHILD,
    ?"source": SOURCE_COLLECTION_URI
}
```

`child` was removed as a child of `STREAM_URI`.

```
{
  "type": "ChildRemoved",
  "from": "user1",
  "child": {
    "id": "552f5caa3004ce448e1e19a2",
    "name": "interesting_stream",
    "uri": "user2/interesting_stream",
    "created": 1429167274609,
    "updated": 1429167274609,
    "status": {
      "color": "#aaaaaa",
      "created": 1429167274609,
      "poster": "552f24f33004785713de674e"
    },
    "owner": "552f24f33004785713de674e"
  },
  "source": null
}
```

## Error reporting

### Correlation
The order in which a client receives responses may not match the order in which requests were made. For error handling, clients may attach a correlation value to any message. If an error occurs for send/receive type message (not for subscriptions), this  correlation will be output in the response message.

The correlation can be any integer value:

```
SEND { "type": "GetStatus", "of": "non/existent/stream", "correlation": 42 }

RECEIVE { "type": "Error", "error": "No such stream.", "correlation": 42 }
```