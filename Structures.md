# Stream
Streams are the top level structures on Blot're. Each stream has a status (color) and some metadata. Here's an example basic structure of a stream:

```
{
  "id": "552f68963004ce448e1e19a5",
  "name": "Vidre",
  "uri": "billyblotre/vidre",
  "created": 1429170326262,
  "updated": 1429170326262,
  "status": {
    "color": "#CC66666",
    "created": 1429170326262,
    "poster": "552f24f33004785713de674e"
  },
  "tags": ["viddy", "well"],
  "owner": "552f24f33004785713de674e"
}
```

* `id` - Short, unique identifier for the stream. Ids are usually used in the [Rest API](rest). Immutable. 
* `name` - The name of the stream. May only contain letters, spaces, numbers, and dollar signs. Case sensitive for display purposes but case insensitive for storage (Streams `"ABC"` and `"abc"` cannot both exist on the same parent.).  Immutable. 
* `uri` - Full path to the stream. The last component of the uri is the name. Note that unlike `name`, `uri` is always lower case. The first component is usually the user who originally created the stream. Uris are usually used in the web socket APIs. Immutable. 
* `created` - When the stream was created.  Immutable. 
* `updated` - When the stream was last updated. This includes updates to the status and tags. Not directly set using APIs.
* `status` - The color of the stream, the whole point.
  * `status.color` - The status color of the stream. Currently, colors must be provided CSS style, six hex digits prefixed with `#`.
  * `status.created` - When the current status was last set. This may be different from `updated` in the stream since this field only tracks status changes.
  * `status.poster` - Id of the user who set the status.
* `tags` - Array of zero or more tags that are set on the stream. See [Tags](tags) for more details. 
* `owner` - Id of the user who owns the stream.