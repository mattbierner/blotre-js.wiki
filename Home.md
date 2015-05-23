## Creation and Configuration
The package export of Blot're is the Blot're client class. This class maintains state and configuration information about the client.

```
var Blotre = require('blotre');

var myClient = new Blotre(); // You can also use Blotre.create()
```

This client class constructor takes three optional arguments: clientInfo, credentials, and confirmation

#### Client Info
The client info holds basic client information about the client application registered with Blot're. 

```
Blotre.create({
    client_id: YOUR_CLIENT_ID,
    client_secret: YOUR_CLIENT_SECRET,
    redirect_uri: YOUR_CLIENT_REDIRECT_URI,
    code: ONETIME_CODE
}); 
```

All of these fields are optional, but specific flows require these fields to be provided. For example, authorization code based flows require `client_id`, `client_secret`, and `redirect_uri`.

#### Credentials
Applications that already have credentials can provide them directly.

```
Blotre.create(CLIENT_INFO, {
    access_token: 'MmFlNzY2NjktZTFkOC00YWE3LTg0OTYtOWRmNzFkMzAxNTE0',
    refresh_token: 'ZTk3ZDEwMTQtMGE5Mi00YzhlLTkyYWEtZjc4YjRlOTM2NjYw'
});
```

The credentials may also contain optional information about the current user and scope, although these are not required.

#### Configuration
The last argument is the client confirmation. This allows customizing the operation of the client application and changing where the client connects.

```
Blotre.create(CLIENT_INFO, null, {
    host: 'blot.re',
    protocol: 'https',
    onCredsChanged: function(client) { ... }
});
```

`host` and `protocol` determine where the client connects. The default is `https://blot.re`.

`onCredsChanged` is a function invoked when the credentials for the current client change. This may happen when a refresh_token is exchanged for a new access token.

## Basic Operations
Blot're.js provides a thin wrapper around the Blot're REST API. Arguments are not validated by the library and options are not hard coded, allowing the Blot're API to change without requiring an update the client. See the [Blot're REST API documentation][blotre-rest] for details on these operations and their results.

All requests return [Bluebird promises][bluebird] to JSON result objects. The optional `options`  parameter that most methods take is transformed into the query string on the request.

#### `getStreams(options)`
Lookup a set of streams.

```
// Get most recent streams
client.getStreams()
    .then(console.log)
    .catch(console.error);

// Lookup streams with "toaster" in their name.
client.getStreams({ query: "toaster"})
    .then(console.log)
    .catch(console.error);
```

#### `createStream(data)`
Create a new stream. Requires authorization.

```
client.createStream({
    name: "Weather",
    uri: 'user1/weather',
    status: { color: '#ff00ff' }
});
```


#### `getStream(id, options)`
Lookup a stream by id.

```
client.getStream('5550fcc9300496217de54ebf', {})
    .then(console.log)
    .catch(console.error);
```

#### `deleteStream(id)`
Delete an existing stream by id. Requires authorization.

```
client.deleteStream('5550fcc9300496217de54ebf')
    .then(console.log)
    .catch(console.error);
```

#### `getStreamStatus(id, options)`
Get the status of a stream by id.

```
client.getStreamStatus('5550fcc9300496217de54ebf', {})
    .then(console.log)
    .catch(console.error);
```

#### `setStreamStatus(id, data)`
Set the status of a stream by id. Requires authorization.

```
client.setStreamStatus('5550fcc9300496217de54ebf', { color: '#ff1a3d'})
    .then(console.log)
    .catch(console.error);
```

#### `getStreamChildren(id, options)`
Get the children of a given stream.

```
client.getStreamChildren('5550fcc9300496217de54ebf', {})
    .then(console.log)
    .catch(console.error);
```

#### `getChild(parentId, childId, options)`
Lookup the child of a stream.

```
client.getChild('5550fcc9300496217de54ebf', '555ae5b53004fc1a44acfe1c', {})
    .then(console.log)
    .catch(console.error);
```

#### `createChild(parentId, childId, options)`
Create a new child. Requires authorization.

```
client.createChild('5550fcc9300496217de54ebf', '555ae5b53004fc1a44acfe1c', {})
    .then(console.log)
    .catch(console.error);
```

#### `deleteChild(parentId, childId)`
Delete an existing child. Requires authorization.

```
client.deleteChild('5550fcc9300496217de54ebf', '555ae5b53004fc1a44acfe1c', {})
    .then(console.log)
    .catch(console.error);
```

## Authorization Code Authorization
The client also provides basic support for [authorization code based authorization on Blotre](https://github.com/mattbierner/blotre/wiki/Authorization-Code).
After a user has authorized your application, this flow exchanges the
authorization code given to your server for new creds.

```
var Blotre = require('blotre');

// Create a basic client with our client info but without creds
var client = Blotre.create({
    client_id: "5558ef1330042320bd1ff8b2",
    client_secret: "Y2JkNzY3ZWMtODVlZS00NjM5LWEyNmUtNzJkOGY2NjdjYTNl",
    redirect_uri: "http://localhost:50000"
});
```

#### `getAuthorizationUrl()`
Returns the url that a user should visit to authorize the current client.

```
client.getAuthorizationUrl(); // https://blot.re/v0/oauth2/authorize?response_type=code&client_id=5558ef1330042320bd1ff8b2&redirect_uri=http%3A%2F%2Flocalhost%3A50000
```

#### `redeemAuthorizationCode(code)`
The user has visited the link now and our server gets the authorization code. Exchange it for a set of creds.

```
client.redeemAuthorizationCode('ZTdmMWMyYjAtYWNmZS00Y2FlLTg2YzAtMDUxZDc5NWYxYmI0')
    .then(console.log)
    .catch(console.error);
```

This only gets the creds, to start using them you must update the client.
```
client.redeemAuthorizationCode('ZTdmMWMyYjAtYWNmZS00Y2FlLTg2YzAtMDUxZDc5NWYxYmI0')
    .then(function(newCreds) {
        client.setCreds(newCreds);
    })
    .catch(console.error);
```

## Disposable Clients
For simple applications, you can also create a [disposable][blotre-disposable] client.

#### `Blotre.createDisposable(client_info, optons)`
Register a new, single use client. This returns a promise to a new Blot're client.

```
Blotre.createDisposable({
    "name": "Toa*",
    "blurb": "The Pintrest of toast."})
    .then(function(client) {
        // Now we have a client id and client secret.
        
        // We still don't have creds but we have an code that we can give to the user
        console.log(
            "Please visit https://blot.re/v0/oauth2/redeem/ and enter: ",
            client.client.code)
    });
```

#### `redeemOnetimeCode(code)`
Later, after the user has authorized, exchange our client creds and the code for a token.

```
client.redeemOnetimeCode('CVOrybcK')
    .then(function(newCreds) {
        client.setCreds(newCreds);
    })
    .catch(console.error);
```


[blotre]: https://blot.re
[blotre-register]: https://github.com/mattbierner/blotre/wiki/registering-a-client
[blotre-rest]: https://github.com/mattbierner/blotre/wiki/REST
[blotre-disposable]: https://github.com/mattbierner/blotre/wiki/single-use-clients

[bluebird]: https://github.com/petkaantonov/bluebird



 