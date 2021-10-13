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

To avoid duplicate code for `location_accuracy`, `getAccuracyMessage` and `formatLocationStatus` now get their formatted string from `getAccuracyUnitString` in `GeoUtils`. 

### Testing
The new code is tested by two new methods of existing classes, both called `locationAccuracyIsFormattedInAppropriateUnit` since they perform essentially the same task of iterating through the accuracy values in `TEST_ACCURACIES` added to`GeoWidgetHelpers`. 

The version in `GeoWidgetUtilsTest` checks results for `gps_result` and `location_accuracy` as returned by their respective methods. In `GeoPolyActivityTest` the test is of the state of `locationStatus` following each fake fix. 
