
FormNavigationTest | whenNavigationSettingsChangeChangesShouldBeReflectedInFormFilling
LocationTrackingAuditTest | locationTrackingIsLogged_andLocationIsLoggedForEachQuestion
FormMapTest | fillingBlankForm_addsInstanceToMap
FillBlankFormTest | searchExpression_ShouldDisplayWhenItContainsOtherAppearanceName


Closes #5358?

#### What has been done to verify that this works as intended?

Tested manually including simulation of failed download. (In any case not possible to test formally for cancel attempt?)

#### Why is this the best possible solution? Were any other approaches considered?
Implements @seadowg's suggestion.

#### How does this change affect users? Describe intentional changes to behavior and behavior that could have accidentally been affected by code changes. In other words, what are the regression risks?
Behaviour is now as proposed. No effect on test results.

#### Do we need any specific form for testing your changes? If so, please attach one.
No.

#### Does this change require updates to documentation? If so, please file an issue [here](https://github.com/getodk/docs/issues/new) and include the link below.
No.

#### Before submitting this PR, please make sure you have:
* [x]  run `./gradlew checkAll` and confirmed all checks still pass OR confirm CircleCI build passes and run `./gradlew connectedDebugAndroidTest` locally.
* [x]  verified that any code or assets from external sources are properly credited in comments and/or in the [about file](https://github.com/getodk/collect/blob/master/collect_app/src/main/assets/open_source_licenses.html).
* [x]  verified that any new UI elements use theme colors. [UI Components Style guidelines](https://github.com/getodk/collect/blob/master/docs/CODE-GUIDELINES.md#ui-components-style-guidelines)
Class	Test
[FormNavigationTest](https://github.com/dimwight/collect/wiki/Fix-for-%235358/org.odk.collect.android.feature.formentry.FormNavigationTest.html)	[whenNavigationSettingsChangeChangesShouldBeReflectedInFormFilling](https://github.com/dimwight/collect/wiki/Fix-for-%235358/org.odk.collect.android.feature.formentry.FormNavigationTest.html#whenNavigationSettingsChangeChangesShouldBeReflectedInFormFilling)
[LocationTrackingAuditTest](https://github.com/dimwight/collect/wiki/Fix-for-%235358/org.odk.collect.android.feature.formentry.backgroundlocation.LocationTrackingAuditTest.html)	[locationTrackingIsLogged_andLocationIsLoggedForEachQuestion](https://github.com/dimwight/collect/wiki/Fix-for-%235358/org.odk.collect.android.feature.formentry.backgroundlocation.LocationTrackingAuditTest.html#locationTrackingIsLogged_andLocationIsLoggedForEachQuestion)
[FormMapTest](https://github.com/dimwight/collect/wiki/Fix-for-%235358/org.odk.collect.android.feature.maps.FormMapTest.html)	[fillingBlankForm_addsInstanceToMap](https://github.com/dimwight/collect/wiki/Fix-for-%235358/org.odk.collect.android.feature.maps.FormMapTest.html#fillingBlankForm_addsInstanceToMap)
[FillBlankFormTest](https://github.com/dimwight/collect/wiki/Fix-for-%235358/org.odk.collect.android.regression.FillBlankFormTest.html)	[searchExpression_ShouldDisplayWhenItContainsOtherAppearanceName](https://github.com/dimwight/collect/wiki/Fix-for-%235358/org.odk.collect.android.regression.FillBlankFormTest.html#searchExpression_ShouldDisplayWhenItContainsOtherAppearanceName)