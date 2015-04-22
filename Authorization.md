Users must authorize your application to make changes to their data. Authorization covers all mutating operations on  both the [[Rest|rest]] and [[Websocket|Web-Socket-Response-API]] APIs.

Blot're uses [OAuth2][oauth2] for authorization. This page cover the process of registering a new client application and using the client to receive user Authorization. 

# Registering a Client
Applications that can be authorized to on behalf of a user must first be registered with Blot're. Here, we'll register a simple client application for testing purposes.

### Creating a Client
Log into the account you wish to use for development and go to [https:blot.re/account/developer](https:blot.re/account/developer)

***

This page lists all the client applications that you own and allows you to manage them. In this case, we have no application, so let's create one. Click on `Create new client`.

***

All client applications must provide the following:

* Name - A human readable name that identifies your application. This is shown to users on the authorization page.
* Blurb - A short description of your application. 
* Uri - A http or https link that provides more information about your application, this is also shown on the authorization page and allows users to learn more about your app.

Along with this information, the authorization page also lets user's know what client applications can do if authorized.

Enter this information and create the new client. You should now see the new client application listed at [https:blot.re/account/developer](https:blot.re/account/developer).

### Client Id and Client Secret
Clients registered with Blot're are like accounts for applications. And, like user accounts, each client has a username (aka client Id) and a password (aka client secret). These are used to authenticated your application against Blot're.

Back on [https:blot.re/account/developer](https:blot.re/account/developer), click on your newly created client. This brings up the client information page. 

***

Both the client Id and secret can be found here. Blot're generates these values when you register a new client. Guard your client secret. If it is compromised, anyone can impersonate your application. If you feel that your client secret has been compromised, click the regenerate button to get a new one. Any applications using the old information will no longer work.

### Redirects
After a user has authorized or denied your client access to their account, the result needs to be send somewhere. And since we don't want to send just *anywhere*, each client must provide one or more valid authorization redirect urls.


[oauth2]: http://oauth.net/2/