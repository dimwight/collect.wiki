https://github.com/getodk/collect/issues/4198

## Design notes

### The issue
#4198 is essentially about display formatting, so the natural starting point in attacking it was to identify strings that display GPS accuracy. They seem to be the following:

- `gps_result` used by `getGeoPointAnswerToDisplay` in `GeoWidgetUtils`, called by `GeoPointActivity` and `GeoPointMapActivity`

- `location_accuracy` used by `getAccuracyMessage` in `GeoPointActivity`, and by 
`formatLocationStatus` in `GeoPointMapActivity`

- `location_status_accuracy` and `location_status_acceptable` used by `updateUi` in `GeoPolyActivity`

### The code
Each format string now needs two versions, for formatting the accuracy value as _cm_ or _m_. So code using these strings has to look at the value so as to
- decide which format to use, and
- where the answer is _cm_ scale the value to match is multiply by 100.

This is coded independently for `gps_result` and `location_status_accuracy` etc. 
To avoid duplicate code for `location_accuracy`, `getAccuracyMessage` and `formatLocationStatus` now get their formatted string from `getAccuracyUnitString` in `GeoWidgetUtils`. 

### Testing