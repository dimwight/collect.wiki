https://github.com/getodk/collect/issues/4198

## Design notes

### The issue

`gps_result` used by `getGeoPointAnswerToDisplay` in `GeoWidgetUtils`, called by `GeoPointActivity` and `GeoPointMapActivity`

`location_accuracy` used by `getAccuracyMessage` in `GeoPointActivity` and by 
`formatLocationStatus` in `GeoPointMapActivity`

`location_status_accuracy` and `location_status_acceptable` used by `updateUi` in `GeoPolyActivity`

### The code
Each format string now needs two versions, for formatting the accuracy value as _cm_ or _m_. So each method using these strings has to look at the value so as to
- decide which to use, and
- where the answer is _cm_ scale the value to match is multiply by 100.

For `location_accuracy` the neatest approach seems to be addding to `GeoWidgetUtils` the intermediate method `getAccuracyUnitString`, which is then called by `getAccuracyMessage` and `formatLocationStatus`

### Testing