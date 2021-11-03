# Import
To work with WebAPI, you need to connect the `steam/webapi` library.
Also WebAPI returns JsonNode, so you need to additionally connect `json`.

```nim
import steam/webapi, json
# or
# import steam, json
```

***

# WebAPI
## Create object `SteamWebAPI`.
Input parameter `key` is optional.
The list of available APIs initializes when creating an object.

```nim
var key = "YOUSTEAMWEBAPIKEY0123456789"
var steamWebAPI = newSteamWebAPI(key)
```

***

## Standard ISteamWebAPIUtil methods
`SteamWebAPI.getSupportedAPIList()` return the `JsonNode` structure of the available interfaces, methods and their parameters for your WebAPI session.

`SteamWebAPI.getServerInfo()` return the `JsonNode` structure of the minimal steam server information.

***

## Call without parameters
```nim
let interfaceName = "ISteamWebAPIUtil"
let methodName = "GetServerInfo"
let versionAPI = 1
let result = steamWebAPI.call(interfaceName, methodName, versionAPI)
```
The parameter `key` is substituted automatically.