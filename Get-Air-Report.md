## GetAirQualityReport()
Returns a dictionary of the current air quality report

```lua
local TfLAPI = require(game.ServerStorage.TfLAPI)

local GetAirReport = TfLAPI.GetAirQualityReport()
local SummaryShort = GetAirReport.ShortTerm
local SummaryExtended = GetAirReport.OverallSummary

local MalformedData = GetAirReport.MalformedReport

-- This is a full details report of the air quality, but has some glitches at the end after requesting, not sure why

print(SummaryShort.." "..SummaryExtended.." MALFORMED: "..MalformedData
```



