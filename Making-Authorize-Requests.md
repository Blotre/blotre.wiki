We can now used the access token to perform operations on behalf of a user with the [[Rest|rest]] and [[Websocket|Web-Socket-Response-API]] APIs.

### Sending Credentials
The preferred way to send credentials is in the HTTP Authorization header. Simply add this to your requests:

```
Authorization: Bearer YmI2NTgyYjMtMzIyYi00NzM2LWI3M2UtOTIzNDhmOWUzNjc0
```

For prototyping, you can also send the token in a `access_token` query parameter:

```
POST https://blot.re/v0/stream?access_token=YmI2NTgyYjMtMzIyYi00NzM2LWI3M2UtOTIzNDhmOWUzNjc0
...
```