## GetLiftDisruptions(SearchAll, Query)
Returns a dictionary of all lift disruptions / searched query ones

```lua
local TfLAPI = require(game.ServerStorage.TfLAPI)
local SearchAll = true -- Search for all stations

local GetDisruptions = TfLAPI.GetLiftDisruptions(SearchAll)
local Results = #GetDisruptions

for i = 1, Results, 1 do
local StopName = GetDisruptions.stopName
local message = GetDisruptions.message

print(StopName.." - "..message)
end
```
