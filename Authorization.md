Applications can read Blot're using the REST or web socket APIs. But what about apps that update status or create new child streams for users? This page covers making authorized API calls on behalf of a user.

Users love apps and they want apps that can pull information into their stream. But at the same time, they don't want to let just *any* old application edit their data. That's where application authorization comes in.

With authorization, your application cam politely request edit privileges from a user. If this user grants the request, your application can then act on their behalf, making edits and performing other authenticated operations.

This page covers:
* [Registering a new client application.](#registering-a-client)
* [Receiving authorization from the user using OAuth 2.](#authorization)
* [Making authorized requests.](#making-authorized-requests)

Authorization is required for all mutating operations in both the [[Rest|rest]] and [[Websocket|Web-Socket-Response-API]] APIs.

# Registering a Client
All applications that wish to perform actions on behalf of a user must first be registered with Blot're. Here, we'll register a simple client application for testing purposes.

### Managing Clients
Log into the account you will use for development and go to [https:blot.re/account/developer](https:blot.re/account/developer)

![Client index page](../blob/master/documentation/wiki/authorization/developer-client-index.png?raw=true)

This page lists all the client applications that you own and allows you to manage them.

### Creating a New Client
In this case, we have no application, so let's create one. Click on `Create new client`.

![Create new client](../blob/master/documentation/wiki/authorization/developer-create-new-client.png?raw=true)

All registered client applications must provide the following:

* Name - A human readable name that identifies your application. This is shown to users on the authorization page.
* Blurb - A short description of your application. 
* Uri - A http or https link that provides more information about your application, this is also shown on the authorization page and allows users to learn more about your app.

Enter information about your client and click create. You should now see the new client application listed at [https:blot.re/account/developer](https:blot.re/account/developer).

![Created new client](../blob/master/documentation/wiki/authorization/developer-created-new-client.png?raw=true)

### Client Management
Back on [https:blot.re/account/developer](https:blot.re/account/developer), click on your newly created client. This brings up the client information page. 

![New client](../blob/master/documentation/wiki/authorization/developer-new-client.png?raw=true)

Clients registered with Blot're are like accounts for applications. And, like user accounts, each client has a username (aka client Id) and a password (aka client secret). These are used to authenticated your application against Blot're. Both the client Id and secret can be found on this page. Blot're generates these values when you register a new client.

Guard your client secret. If it is compromised, anyone can impersonate your application. If you feel that your client secret has been compromised, click the regenerate button to get a new one. Any applications using the old information will no longer work.

### Editing Redirects
To receive user authorization, our client will first display a page hosted on Blot're to the user. After the user has either allowed or denied access to our client app, Blot're needs to send the results back to your server. But we don't want to send these credentials just *anywhere*, so each client must provide one or more valid authorization redirect urls.

On your client page you enter up to 10 valid http or https redirects for a client

![New client with redirects](../blob/master/documentation/wiki/authorization/developer-new-client-with-redirects.png?raw=true)

Our new client now is fully registered and ready to be used for authorization. 


# Authorization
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