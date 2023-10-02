I can't actually see how to adapt `GeoPointMapActivityTest` as suggested
>This is already set up to test the Activity, and you can use Espresso...

Can you point me to a worked example?

Or is the idea of testing this feature somewhat of a counsel of perfection anyway?
Especially as the analogous feature in `GeoPolyActivity` isn't tested.

Incidentally, test `shouldReturnPointFromLastLocationFix` fails with 
>Expected: is "5.0 6.0 7.0 8.0"
     but: was "5.049710129133924 6.084455324744259 0.0 0.0"
---------------------
Fixes #5293

#### What has been done to verify that this works as intended?
Tested manually. Couldn't see any tests in `GeoPolyActivityTest` suitable for reworking in `GeoPointMapActivityTest`.

#### Why is this the best possible solution? Were any other approaches considered?
New override of `onBackPressed` in `GeoPointMapActivity` by analogy with `GeoPolyActivity`.

#### How does this change affect users? Describe intentional changes to behavior and behavior that could have accidentally been affected by code changes. In other words, what are the regression risks?
Behaviour is now as desired. No impact on tests.

#### Do we need any specific form for testing your changes? If so, please attach one.
No.
#### Does this change require updates to documentation? If so, please file an issue [here](https://github.com/getodk/docs/issues/new) and include the link below.
No.

#### Before submitting this PR, please make sure you have:
- [x] run `./gradlew checkAll` and confirmed all checks still pass OR confirm CircleCI build passes and run `./gradlew connectedDebugAndroidTest` locally.
- [x] verified that any code or assets from external sources are properly credited in comments and/or in the [about file](https://github.com/getodk/collect/blob/master/collect_app/src/main/assets/open_source_licenses.html).
- [x] verified that any new UI elements use theme colors. [UI Components Style guidelines](https://github.com/getodk/collect/blob/master/docs/CODE-GUIDELINES.md#ui-components-style-guidelines)