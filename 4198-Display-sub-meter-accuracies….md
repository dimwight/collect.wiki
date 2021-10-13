https://github.com/getodk/collect/issues/4198

## Design notes

### The issue
#4198 is essentially about display formatting, so the natural starting point in attacking it was to identify strings that display GPS accuracy. They seem to be the following:
- `gps_result` used by `getGeoPointAnswerToDisplay` in `GeoWidgetUtils`, called by `GeoPointActivity` and by `GeoPointMapActivity`
- `location_status_accuracy` etc used by `updateUi` in `GeoPolyActivity`
- `location_accuracy` used by `getAccuracyMessage` in `GeoPointActivity`, and by 
`formatLocationStatus` in `GeoPointMapActivity`


### The code
Each format string now needs two versions, for formatting the accuracy value as _cm_ or _m_. So code using these strings has to look at the value so as to
- decide which format to use, and
- where the answer is _cm_, scale the value to match ie multiply by 100.

This is coded independently for `gps_result` and `location_status_accuracy` etc, with the complication that `getGeoPointAnswerToDisplay` which uses `gps_result` has to extract the accuracy value from its string `answer` parameter. 

To avoid duplicate code for `location_accuracy`, `getAccuracyMessage` and `formatLocationStatus` now get their formatted string from `getAccuracyUnitString` in `GeoWidgetUtils`. 

In addition to the formal testing described below, there was a need to simulate cm accuracy if only to ensure coverage of all occurrences in the UI. So I've added `simulatedAccuracy` to `GeoWidgetUtils`, for use when `simulateAccuracy` is set, and applied these in suitable locations (including a speculative mod to `FormEntryPromptUtils`). 

[They're defined public and non-static to enable use in an Espresso test based on the form defined in _[geowidgets.xlsx]()_ and used for manual testing.]   

### Testing