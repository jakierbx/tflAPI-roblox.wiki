## GetTubeOrBusLineStatus(line)
Returns the status and reason of delay for a tube line or bus route

```lua
local TfLAPI = require(game.ServerStorage.TfLAPI)
local Line = "jubilee"

local GetStatus = TfLAPI.GetTubeOrBusLineStatus(Line)

print(GetStatus.Status)
print(ReasonOfDelay.Reason)
```