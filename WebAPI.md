# Import
To work with WebAPI, you need to connect the `steam/webapi` library.
Also WebAPI returns JsonNode, so you need to additionally connect `json`.

```nim
import steam/webapi, json
```

***

# How to use

To work with Steam WebAPI, you need to create an object `SteamWebAPI`. Input parameter `key` is optional.

```nim
var key = "YOUSTEAMWEBAPIKEY0123456789"
var steamWebAPI = newSteamWebAPI(key)
# or
# var steamWebAPI = newSteamWebAPI()
```


