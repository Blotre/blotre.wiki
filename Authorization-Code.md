Blot're currently supports OAuth 2 authorization with authorization code based flow. 

### Authorization 
The main authorization endpoint is: `https://blot.re/v0/oauth2/authorize`. The following parameters must also be provided:

* response_type - Only `code` is supported at the moment.
* client_id
* redirect_uri - Where the send the response. This must exactly match one of the redirect uris registered to the client.


Using our example client, we construct the following url:

```
https://blot.re/v0/oauth2/authorize?response_type=code&client_id=553defdbe4b0b25be7761613&redirect_uri=http://localhost:9000
```

Users must visit this page in their browser, they will be prompted to login and authorize your application.

![Authorization page](../blob/master/documentation/wiki/authorization/authorize.png?raw=true)

If the user accepts, Blot're redirects them to the redirect url along with an authorization code:

```
http://localhost:9000?code=OGU0YzE3ZWItZWU2Zi00N2I0LWI0NzQtNWIyZTQxNTM0ZmMx
```

If the user denies access, no authorization code is generated and the user is redirect with an error message instead

```
http://localhost:9000?error=access_denied&error_description=User+rejected+access+for+your+application
```

### Access Token
The authorization code confirms that the user granted your client authorization to act on their behalf, but we still have to obtain credentials in order to make these requests.

We now need to replay the authorization code against Blot're in order to receive an access token. This POST request must be made from your server against `https://blot.re/v0/oauth2/access_token`. The following parameters are required:

* grant_type - Set to "authorization_code"
* client_id - Must match what was used before.
* redirect_ui - Must match what was used before.
* code - The authorization code received.
* client_secret

Using our example client, this request looks like:

```
POST

https://blot.re/v0/oauth2/access_token?grant_type=authorization_code&client_id=553defdbe4b0b25be7761613&redirect_uri=http://localhost:9000&client_secret=NWI4ZTZjZDAtZTJjMi00NzJmLTg4OTQtN2UwMWQ3ZDU5MGYw&code=OGU0YzE3ZWItZWU2Zi00N2I0LWI0NzQtNWIyZTQxNTM0ZmMx
```

If this is successful, the server responds with JSON containing the new access token: 

```
{
    "access_token": "YmI2NTgyYjMtMzIyYi00NzM2LWI3M2UtOTIzNDhmOWUzNjc0",
    "token_type": "bearer",
    "expires_in": 259200
}
```

Client side oath2 helper libraries can simplify this process.

# Making Authorized Requests
We can now used the access token to perform operations on behalf of a user with the [[Rest|rest]] and [[Websocket|Web-Socket-Response-API]] APIs.

### Sending Credentials
The preferred way to send credentials is in the HTTP Authorization header. Simply add this to your requests:

```
Authorization: Bearer YmI2NTgyYjMtMzIyYi00NzM2LWI3M2UtOTIzNDhmOWUzNjc0
```

For prototyping, you can also send the token in a `access_token` query parameter:

```
POST https://blot.re/v0/stream?access_token=YmI2NTgyYjMtMzIyYi00NzM2LWI3M2UtOTIzNDhmOWUzNjc0
```


[oauth2]: http://oauth.net/2/