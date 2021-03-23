##  GetTrainArrivalTimes(line, stationid, direction)
Returns a dictionary of all the upcoming train arrival times

```lua

local TfLAPI = require(game.ServerStorage.TfLAPI)

local line = "jubilee" -- line name
local id = "940GZZLUSTM" -- naptan Id
local direction = "Outbound" -- Inbound or Outbound

local GetTrainArrivals = TfLAPI.GetTrainArrivalTimes(line, id, direction)
local TotalSearchResults = #GetTrainArrivals

local MapLocation = GetTrainArrivals[1].currentlyAt,
local Towards = GetTrainArrivals[1].destinationStation,
local trainID = GetTrainArrivals[1].trainId,
local ArrivalSeconds = GetTrainArrivals[1].arrivesInSeconds
local ArrivalMinutes = GetTrainArrivals[1].arrivesInMinutes
```

