All applications that wish to perform actions on behalf of a user must first be registered with Blot're. Here, we'll register a simple client application for testing purposes.

### Managing Clients
Log into the account you will use for development and go to [https://blot.re/account/developer](https://blot.re/account/developer)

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

