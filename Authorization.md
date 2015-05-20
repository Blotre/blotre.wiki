Applications can read Blot're using the REST or web socket APIs. But what about apps that update status or create new child streams for users? This page covers making authorized API calls on behalf of a user.

Authorization allows your application to politely request a user's permission to edit their streams. If the user grants your request, your application can obtain credentials that allow it to act on the user's behalf.

This covers:
* [Registering a new client application.](registering-a-client)
* [OAuth2 authorization code flow.](Authorization-Code)
* [Disposable / Single use clients.](single-use-clients)
* [Refresh Tokens.](refresh-token)
* [Making authorized requests.](Making-Authorize-Requests)
* [Revoking tokens.](Revoking-tokens)
* [Token Info.](Token-info)

Authorization is required for all mutating operations in both the [[REST|rest]] and [[Websocket|Web-Socket-Response-API]] APIs.