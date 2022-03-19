
### The issue
Several strings are used to display GPS accuracy:
- `gps_result` by `getGeoPointAnswerToDisplay` in `GeoWidgetUtils`
- `location_status_accuracy` etc by `updateUi` in `GeoPolyActivity`
- `location_accuracy` by `getAccuracyMessage` in `GeoPointActivity`, and by 
`formatLocationStatus` in `GeoPointMapActivity` 

### The update
Each format string now needs two variants, for formatting accuracy as _cm_ or _m_. So code using these strings has to look at the accuracy value so as to
- decide which format to use, and
- where the answer is _cm_, scale the value to match ie multiply by 100.

As suggested by @seadowg this is now encapsulated in a single method, returning the appropriate string; affected methods are adjusted to match.

This is coded independently for `gps_result` and `location_status_accuracy` etc, with the complication that `getGeoPointAnswerToDisplay` which uses `gps_result` has to extract the accuracy value from its `answer` parameter. 

To avoid duplicating code for `location_accuracy`, `getAccuracyMessage` and `formatLocationStatus` now get their formatted string from `getAccuracyUnitString` in `GeoUtils`. 

Although `truncateDouble` is no longer called by `getAccuracyMessage` its logic is still required in a couple of places. So it has been made static and moved to `GeoUtils` as `truncateDoubleValue`, to avoid confusion with `truncateDouble` in `GeoWidgetUtils`. 

#### The strings
The [previous version](https://github.com/getodk/collect/pull/4866) of this PR replaced each existing string with a pair suffixed `_m` and `_cm`. This however implied a significant burden of localisation for a cosmetic change that will be visible to very few users in at least the medium term. 

For this revision the existing strings are retained for _m_ formatting, with new strings only for _cm_. The new strings are commented as `<!-- Low-priority for localisation -->`, given that the few users who encounter them will almost certainly understand the default. 

### Simulation
In addition to the formal testing described below, there was a need to simulate cm accuracy so as to confirm coverage of all occurrences in the UI. 

So for now at least `SIMULATED_ACCURACY` has been added to `GeoUtils`, for use when `simulateAccuracy` is set. It replaces real accuracy values to enable manual confirmation that _cm_ formatting is applied when appropriate (including a pretty specious mod to `FormEntryPromptUtils`). 

The form defined in _[geowidgets.xlsx](https://docs.google.com/spreadsheets/d/1EmJEGv_rzSJspxqcn9flUMxRPJaDw1bL/edit)_ can be used to test with suitable values for `SIMULATED_ACCURACY`.

### Testing
The new code is tested by three new methods added to (mostly) existing classes, all called `locationAccuracyIsFormattedInAppropriateUnit` since they perform essentially the same task by iterating through the `TEST_ACCURACIES` added to `GeoUtils`. 

The variants in `GeoWidgetUtilsTest` and `GeoUtilsTest` check results for `gps_result` and `location_accuracy` as returned by their respective methods. In `GeoPolyActivityTest_Old` the test is of the state of `location_status_accuracy` following a fake fix. 

The rationale for `GeoPolyActivityTest_Old` is that the work for this PR was largely completed before the recent improvements to geolocation code. The updated `GeoPolyActivityTest` doesn't seem to lend itself to the test defined within the framework of the old class, so for the time being this has been partially reinstated as `_Old`.

Two further tests have been updated:

- The new implementation of `getGeoPointAnswerToDisplay` necessitates an update in  `GeoWidgetUtilsTest`to `getAnswerToDisplay…returnsAnswer`, which in fact only tests currently for accuracies below 1 m.

- `GeoPointMapActivityTest` has been updated for now to switch off simulation.

-------
Addresses #4198 (further reworking of #4866, #4966)

### What has been done to verify that this works as intended?
See 'Simulation' and 'Testing' below.

#### Why is this the best possible solution? Were any other approaches considered?
Improved and simplified thanks to @seadowg suggestions.
See 'The issue' and 'The update' below.

#### How does this change affect users? Describe intentional changes to behavior and behavior that could have accidentally been affected by code changes. In other words, what are the regression risks?
None?

#### Do we need any specific form for testing your changes? If so, please attach one.
_[geowidgets.xlsx](https://docs.google.com/spreadsheets/d/1EmJEGv_rzSJspxqcn9flUMxRPJaDw1bL)_ used for development testing, see 'Simulation' below.

#### Does this change require updates to documentation? If so, please file an issue [here]( https://github.com/getodk/docs/issues/new) and include the link below.
No.

#### Before submitting this PR, please make sure you have:
- [x] run `./gradlew checkAll` and confirmed all checks still pass OR confirm CircleCI build passes and run `./gradlew connectedDebugAndroidTest` locally.
- [x] verified that any code or assets from external sources are properly credited in comments and/or in the [about file](https://github.com/getodk/collect/blob/master/collect_app/src/main/assets/open_source_licenses.html).
- [x] verified that any new UI elements use theme colors. [UI Components Style guidelines](https://github.com/getodk/collect/blob/master/docs/CODE-GUIDELINES.md#ui-components-style-guidelines)
