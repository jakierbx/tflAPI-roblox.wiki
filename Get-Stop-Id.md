## GetStopIdFromName(query,  tube)
Returns the status and reason of delay for a tube line or bus route

**`This function can be return invalid data so it is recommended you go find the stop name on the TfL website, and then copy the napton ID located in the link`**


```lua
local TfLAPI = require(game.ServerStorage.TfLAPI)
local Query = "Victoria"

local StationId
local TubeStation = true

local GetId = TfLAPI.GetStopIdFromName(Query, TubeStation)

print(GetId[1].StationName)
GetId[1].StationId = StationId

```