The Blot're REST API can be found at `https://blot.re/v0/api/`. Basic operations for streams and users are supported.

# Stream

#### GET `api/stream/ID`
Get a stream.

**Example**
```
https://blot.re/v0/api/stream/552f25793004785713de6750
```

```
{
  "id": "552f25793004785713de6750",
  "name": "child1",
  "uri": "user/child1",
  "created": 1429153145591,
  "updated": 1429160419760,
  "status": {
    "color": "#0000ff",
    "created": 1429160419760,
    "poster": "552f24f33004785713de674e"
  },
  "owner": "552f24f33004785713de674e"
}
```

**Errors**

* 404 - The stream does not exist.

#### PUT `api/stream`
```
{
  "name": NEW_STREAM_NAME,
  "uri": NEW_STREAM_URI,
  ?"status": STATUS
}
```

Create a new stream. [Requires user authorization.][authorization] An optional initial status can also be provided.

Root streams cannot be created using the public APIs. All new streams must be the child of an existing stream. The parent is derived from the `uri` of the new stream. The requesting user must have ownership of the parent stream.

**Example**
```
https://blot.re/v0/api/stream
{
  "name": "newStream",
  "uri": "user1/newStream",
  "status": {
     "color": "0x0000ff"
  }
}
```

```
{
  "id": "552f68963004ce448e1e19a5",
  "name": "newStream",
  "uri": "user1/newStream",
  "created": 1429170326262,
  "updated": 1429170326262,
  "status": {
    "color": "#0x0000ff",
    "created": 1429170326262,
    "poster": "552f24f33004785713de674e"
  },
  "owner": "552f24f33004785713de674e"
}
```

**Errors**

* 401 - User does not own the parent stream.
* 404 - Parent stream does not exist. 
* 409 - A stream with the requested URI already exists.
* 409 - Stream name and uri do not match. 
* 409 - Stream name is not valid. 

#### GET `api/stream/ID/status`
Gets the status of a stream.

**Example**
```
https://blot.re/v0/api/stream/552f25793004785713de6750/status
```

```
{
  "color": "#0000ff",
  "created": 1429160419760,
  "poster": "552f24f33004785713de674e"
}
```

**Errors**

* 404 - The stream does not exist.

#### POST `api/stream/ID/status`
```
{
  "color": COLOR_IN_HEX
}
```

Update the status of an existing stream.

Requesting user must have ownership of the stream.

**Example**
```
https://blot.re/v0/api/stream/552f25793004785713de6750/status
{
  "color": "#0x0000ff"
}
```

```
{
  "color": "#0000ff",
  "created": 1429160419760,
  "poster": "552f24f33004785713de674e"
}
```

**Errors**

* 401 - User does not own the stream.
* 404 - Stream does not exist. 
* 409 - Stream name and uri do not match. 
* 400 - Invalid data.


#### GET `api/stream/ID/children`
Get Children.

#### GET `api/stream/ID/children/CHILD_ID`
Get child.

#### PUT `api/stream/ID/children/CHILD_ID`
Create child.

#### DELETE `/v0/api/stream/ID/children/CHILD_ID`
Delete child.

# User


[authorization]: authorization