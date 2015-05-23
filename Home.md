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
If you application has 