The web socket send/receive API is roughly the equivalent of the [REST API](rest), but over a web socket. Each client message will produce a single response message. Some operations require [user authorization.][authorization]

For realtime event notifications, see the [web socket based subscription API](subscriptions). The subscription API and the send/receive API can operate over the same socket.

**Stream Operations**
* [Get stream.](getstream)
* [Get status.](getstatus)
* [Set status.](setstatus)

# Basics

### Responses
Each request sent over the socket will produce one response message (unless there is an internal server error). The order in which requests are sent may not match the order in which their responses are received. 

A response may:
* Returned requested data.
* Acknowledge that an operation completed successfully.
* Report that an error occured.

### Correlation
We generally recommend that you design your application to be agnostic about message ordering. But sometimes it helps to know which request produced the received response. This is especially true for error messages. 

Blot're allows you to attach a unique id to requests so that the requests can be correlated with responses. If the correlation id is provided, the response message sent back to your application, error or success, will have the same correlation value.

```
SEND { "type": "GetStatus", "of": "non/existent/stream", "correlation": 42 }

RECEIVE { "type": "Error", "error": "No such stream.", "correlation": 42 }
```

The correlation id can be any integer value. Blot're provides zero logic for correlation, your client is fully responsible for generating and understanding the meaning of this the correlation id. Correlation also is not required.


# Stream Operations

#### `GetStream`
```
{
    "type": "GetStream",
    "uri": STREAM_URL
}
```

Lookup a stream by uri.

**Example**
```
SEND {
  "type": "GetStream",
  "uri": "user1/stream1"
}
```

```
RECEIVE {
  "type": "Stream",
  "correlation": 0,
  "id": "553d7e6f30043b38ce3f7050",
  "name": "stream1",
  "uri": "user1/stream1",
  "created": 1430093423080,
  "updated": 1430456148918,
  "status": {
    "color": "#333333",
    "created": 1430456148918,
    "poster": "553d7e6b30043b38ce3f704e"
  },
  "owner": "553d7e6b30043b38ce3f704e"
}
```

**Errors**
* Stream does not exist.

----

#### `GetStatus`
```
{
    "type": "GetStatus",
    "of": STREAM_URL
}
```

Gets the current status of a stream.

**Example**
```
SEND { "type": "GetStatus", "of": "user1/stream" }

RECIEVE {
  "type": "StreamStatus",
  "uri": "user1/stream",
  "status": {
    "color": "#0000ff",
    "created": 1429160419760,
    "poster": "552f24f33004785713de674e"
  }
}
```

**Errors**
* The target stream does not exist.

----

#### `SetStatus`
```
{
  "type": "SetStatus",
  "of": STREAM_URL,
  "status": {
    "color": #COLOR_IN_HEX
  } 
}
```

Set the status of a stream. Requires [user authorization][authorization]

**Example**
```
SEND {
  "type": "SetStatus",
  "of": "user1/stream",
  "status": {
    "color": "#ff0000"
  }
}
```

```
RECIEVE {
  "type": "StreamStatus",
  "uri": "user1/stream",
  "status": {
    "color": "#ff0000",
    "created": 1429160419760,
    "poster": "552f24f33004785713de674e"
  }
}
```

**Errors**
* The target stream does not exist.
* The user does not have permission to edit the stream.
* Invalid data was provided.
* The status color was invalid


[authorization]: authorization