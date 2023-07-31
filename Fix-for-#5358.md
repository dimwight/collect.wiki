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

[SavePointTest](https://github.com/dimwight/collect/wiki/Fix-for-%235547/org.odk.collect.android.feature.formentry.SavePointTest.html)	[whenEditing_savePointIsCreatedWhenLeavingTheApp](https://github.com/dimwight/collect/wiki/Fix-for-%235547/org.odk.collect.android.feature.formentry.SavePointTest.html#whenEditing_savePointIsCreatedWhenLeavingTheApp)
[IdentifyUserTest](https://github.com/dimwight/collect/wiki/Fix-for-%235547/org.odk.collect.android.feature.formentry.audit.IdentifyUserTest.html)	[openingForm_andRotating_remainsOnIdentityPrompt](https://github.com/dimwight/collect/wiki/Fix-for-%235547/org.odk.collect.android.feature.formentry.audit.IdentifyUserTest.html#openingForm_andRotating_remainsOnIdentityPrompt)
[PreviouslyDownloadedOnlyTest](https://github.com/dimwight/collect/wiki/Fix-for-%235547/org.odk.collect.android.feature.formmanagement.PreviouslyDownloadedOnlyTest.html)	[whenPreviouslyDownloadedOnlyEnabledWithAutomaticDownload_checkingAutoDownload_downloadsUpdatedForms_andDisplaysNotification](https://github.com/dimwight/collect/wiki/Fix-for-%235547/org.odk.collect.android.feature.formmanagement.PreviouslyDownloadedOnlyTest.html#whenPreviouslyDownloadedOnlyEnabledWithAutomaticDownload_checkingAutoDownload_downloadsUpdatedForms_andDisplaysNotification)
[FormMapTest](https://github.com/dimwight/collect/wiki/Fix-for-%235547/org.odk.collect.android.feature.maps.FormMapTest.html)	[fillingBlankForm_addsInstanceToMap](https://github.com/dimwight/collect/wiki/Fix-for-%235547/org.odk.collect.android.feature.maps.FormMapTest.html#fillingBlankForm_addsInstanceToMap)
[AboutPageTest](https://github.com/dimwight/collect/wiki/Fix-for-%235547/org.odk.collect.android.regression.AboutPageTest.html)	[when_OpenSourcesLibrariesLicenses_should_openSourceLicensesTitleBeDisplayed](https://github.com/dimwight/collect/wiki/Fix-for-%235547/org.odk.collect.android.regression.AboutPageTest.html#when_OpenSourcesLibrariesLicenses_should_openSourceLicensesTitleBeDisplayed)