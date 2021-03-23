## GetBusArrivalTimes(stopid)
Returns a dictionary of all the upcoming bus arrival times

```lua
local TfLAPI = require(game.ServerStorage.TfLAPI)

local id = "490000248ZZ" --naptan Id

local GetBusArrivals = TfLAPI.GetBusArrivalTimes(id)

local Towards = GetBusArrivals[1].destinationStation,
local Route = GetBusArrivals[1].busRoute,
local ArrivalSeconds = GetTrainArrivals[1].arrivesInSeconds
local ArrivalMinutes = GetTrainArrivals[1].arrivesInMinutes
```
