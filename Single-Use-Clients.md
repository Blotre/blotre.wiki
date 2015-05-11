For quick prototyping and simple client applications, the normal OAuth2 authorization code based flow may have too much overhead. It is still the preferred method of authorization, but we also provide a simplified alternative that may fit certain use cases better: Single use client applications.

### Why?
Consider the following scenario:

* You purchase a new IoT ready toaster and want to get it all hooked up to Blot're.
* But unfortunately, you purchased the low end model without builtin web browser. 
* How does the toaster manufacturer allow you to authorize your new toaster against your Blot're account?

Preferably the manufacturer would set up their own server to handle Blot're authorization, and then hands the credentials back to the toaster. But this centralization is not great. What if the manufacture stops supporting your toaster and what about the toaster hobbyists that build their own toasters? They probably don't want the overhead of setting up a public server.

Of course you can get around all this hassle by embedding your client id and client secret into the toaster itself. But that's no good. 

### What?
A single use client application is a client application that can be used to authorize and obtain an access token for, at most, one user. Once a user authorizes against a single user client, the client is consumed and cannot be used for further authorizations. Other than that, single use clients are just like normal client applications.

It attempts to solve the following:

* Dumb client. The client app can make web calls to the Blot're api and that's it.
* Internal client. The client app can communicate with Blot're but Blot're cannot communicate with it. This prevents that authorization code based flows from working since they rely on redirects.
* Decentralized and easy startup. The client can talk directly to Blot're to authorize. 
* Decouple user from client. The OAuth2 implicit flow will not work because the client is dumb. Instead, the user has a smart device to perform the actual authorization flow.
* No shared credentials. In the authorization code flow, a single client application can get an access token for many users. This make embedding creds inside of an application or webpage unsafe. 
* Low user overhead. The user's action should be no more difficult than the regular authorization flow.


## Single Use Client Flow

### Creating a Single Use Client