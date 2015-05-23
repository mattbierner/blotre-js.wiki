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


