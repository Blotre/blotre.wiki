The Blot're REST API exposes a few basic operations.

# Stream

#### GET `api/stream/ID`
Get data about a stream.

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
Create Stream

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
Updates the status of a stream.

#### GET `api/stream/ID/children`
Get Children.

#### GET `api/stream/ID/children/CHILD_ID`
Get child.

#### PUT `api/stream/ID/children/CHILD_ID`
Create child.

#### DELETE `/v0/api/stream/ID/children/CHILD_ID`
Delete child.

# User