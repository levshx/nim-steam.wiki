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

[Get steam WebAPI key](https://steamcommunity.com/dev/apikey)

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

## Call with params
Method `newParam` return `Param` and takes 2 string values, where the first is name, the second is value.
To call you need to pass the sequence `Param`.
```nim
let params = @[newParam("appid","730"), newParam("version","5")]

let interfaceName = "ISteamApps"
let methodName = "UpToDateCheck"
let versionAPI = 1

let result = steamWebAPI.call(interfaceName, methodName, versionAPI, params)

# result
# @[{"response":{"success":true,"up_to_date":false,"version_is_listable":false,"required_version":13807,"message":"Your server is out of date, please upgrade"}}]
```
The parameter `key` is substituted automatically.