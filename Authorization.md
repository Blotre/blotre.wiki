Applications can read Blot're using the REST or web socket APIs. But what about apps that update status or create new child streams for users? This page covers making authorized API calls on behalf of a user.

Authorization allows your application to politely request a user's permission to edit their streams. If the user grants your request, your application can obtain credentials that allow it to act on the user's behalf.

This covers:
* [Registering a new client application.](registering-a-client)
* [Receiving authorization from the user using OAuth 2.](authorization)
* [Making authorized requests.](making-authorized-requests)

Authorization is required for all mutating operations in both the [[Rest|rest]] and [[Websocket|Web-Socket-Response-API]] APIs.
