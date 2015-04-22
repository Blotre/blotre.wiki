Users must authorize your application to make changes to their data. Authorization covers all mutating operations on  both the [[Rest|rest]] and [[Websocket|web socket]] Apis.

Blot're uses OAuth2 for authorization. This page cover the process of registering a new client application and using the client to receive user Authorization. 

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
