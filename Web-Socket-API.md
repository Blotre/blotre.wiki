The Blot're web service based API allows subscribing to realtime stream events. Many REST type API calls can also be made over the socket API.

# Subscriptions
Subscriptions allow your app to receive updates from Blot're when a stream is changed.

## Messages

#### `Subscribe`
```
{
    "type": "Subscribe",
    "to": STREAM_URL 
}
```

Subscribes to events on a given stream. This includes status updates, child add, and child remove.

This is a noop if the requested stream does not exist or if a subscription to the stream already exists. Subscriptions are not ref counted internally.

#### `Unsubscribe`
```
{
    "type": "Unsubscribe",
    "to": STREAM_URL 
}
```

Unsubscribes to a given stream. Because subscriptions are not ref counted, `Unsubscribe ` stops all updates even if `Subscribe` was called multiple times for the stream.



## 