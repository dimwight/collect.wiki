Addresses #4198

#### What has been done to verify that this works as intended?
See 'Testing' below.

#### Why is this the best possible solution? Were any other approaches considered?
See 'The issue' and 'The code' below.

#### How does this change affect users? Describe intentional changes to behavior and behavior that could have accidentally been affected by code changes. In other words, what are the regression risks?
None?

#### Do we need any specific form for testing your changes? If so, please attach one.
None.

#### Does this change require updates to documentation? If so, please file an issue [here]( https://github.com/getodk/docs/issues/new) and include the link below.
No.

#### Before submitting this PR, please make sure you have:
- [x] run `./gradlew checkAll` and confirmed all checks still pass OR confirm CircleCI build passes and run `./gradlew connectedDebugAndroidTest` locally.
- [x] verified that any code or assets from external sources are properly credited in comments and/or in the [about file](https://github.com/getodk/collect/blob/master/collect_app/src/main/assets/open_source_licenses.html).
- [x] verified that any new UI elements use theme colors. [UI Components Style guidelines](https://github.com/getodk/collect/blob/master/docs/CODE-GUIDELINES.md#ui-components-style-guidelines)

### The issue
#4198 is essentially about display formatting, so the natural starting point in attacking it was to identify strings that display GPS accuracy. They seem to be the following:
- `gps_result` used by `getGeoPointAnswerToDisplay` in `GeoWidgetUtils`, called by `GeoPointActivity` and by `GeoPointMapActivity`
- `location_status_accuracy` etc used by `updateUi` in `GeoPolyActivity`
- `location_accuracy` used by `getAccuracyMessage` in `GeoPointActivity`, and by 
`formatLocationStatus` in `GeoPointMapActivity`

### The code
Each format string now needs two variants, for formatting accuracy as _cm_ or _m_. So code using these strings has to look at the value so as to
- decide which format to use, and
- where the answer is _cm_, scale the value to match ie multiply by 100.

This is coded independently for `gps_result` and `location_status_accuracy` etc, with the complication that `getGeoPointAnswerToDisplay` which uses `gps_result` has to extract the accuracy value from its `answer` parameter. 

To avoid duplicate code for `location_accuracy`, `getAccuracyMessage` and `formatLocationStatus` now get their formatted string from `getAccuracyUnitString` in `GeoUtils`. 

### Simulation
In addition to the formal testing described below, there was a need to simulate cm accuracy so as to confirm coverage of all occurrences in the UI. 

So for now at least `simulatedAccuracy` has been added to `GeoUtils`, for use when `simulateAccuracy` is set, and intercepts accuracy values to enable manual confirmation that _cm_ formatting is applied when appropriate (including a fairly specious mod to `FormEntryPromptUtils`). 

### Testing
The new code is tested by three new methods added to existing classes, all called `locationAccuracyIsFormattedInAppropriateUnit` since they perform essentially the same task by iterating through the `TEST_ACCURACIES` added to `GeoUtils`. 

The variants in `GeoWidgetUtilsTest` and `GeoUtilsTest` check results for `gps_result` and `location_accuracy` as returned by their respective methods. In `GeoPolyActivityTest` the test is of the state of `locationStatus` following each fake fix. 

The changes to the implementation of `getGeoPointAnswerToDisplay` and `updateUi` can break some existing tests when the accuracy value is < 1. So in `GeoWidgetUtilsTest`, `?` and `` have been updated, as has `?` in `GeoPolyActivityTest`. 

I've also taken the opportunity to replace `?` with `?`which supplies a more realistic range of test inputs to `GeoWidgetUtilsTest`: in particular E/S latitudes/longitudes.


