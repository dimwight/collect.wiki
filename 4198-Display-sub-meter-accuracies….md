https://github.com/getodk/collect/issues/4198

## Design notes

### The issue

`gps_result` used by `getGeoPointAnswerToDisplay` in `GeoWidgetUtils`, called by `GeoPointActivity` and `GeoPointMapActivity`

`location_accuracy` used by `getAccuracyMessage` in `GeoPointActivity` and by 
`formatLocationStatus` in `GeoPointMapActivity`

`location_status_accuracy` and `location_status_acceptable` used by `updateUi` in `GeoPolyActivity`

### The code
All strings now need two versions, one each for formatting the accuracy value in cm and metres.

### Testing