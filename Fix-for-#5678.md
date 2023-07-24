Closes #5678?

#### What has been done to verify that this works as intended?

Tested manually.

#### Why is this the best possible solution? Were any other approaches considered?

Seems to be "the simplest thing that could possibly work". More elegant alternatives could be to change the signature of `FormEntryViewModel.getValidationResult` to reflect the actual class; or completely encapsulate with something like `resetValidationResult`.

#### How does this change affect users? Describe intentional changes to behavior and behavior that could have accidentally been affected by code changes. In other words, what are the regression risks?
Behaviour is now as expected. Doesn't break any tests.

#### Do we need any specific form for testing your changes? If so, please attach one.
No?

#### Does this change require updates to documentation? If so, please file an issue [here](https://github.com/getodk/docs/issues/new) and include the link below.
No.

#### Before submitting this PR, please make sure you have:
* [x]  run `./gradlew checkAll` and confirmed all checks still pass OR confirm CircleCI build passes and run `./gradlew connectedDebugAndroidTest` locally.
* [x]  verified that any code or assets from external sources are properly credited in comments and/or in the [about file](https://github.com/getodk/collect/blob/master/collect_app/src/main/assets/open_source_licenses.html).
* [x]  verified that any new UI elements use theme colors. [UI Components Style guidelines](https://github.com/getodk/collect/blob/master/docs/CODE-GUIDELINES.md#ui-components-style-guidelines)

Addresses #5678.

#### What has been done to verify that this works as intended?
Tested in new `FieldlistFocusTest`.

#### Why is this the best possible solution? Were any other approaches considered?
Seems a simple way to address this unresolved issue, see 'Design notes' below.

#### How does this change affect users? Describe intentional changes to behavior and behavior that could have accidentally been affected by code changes. In other words, what are the regression risks? 
Behaviour is more intuitive than currently. Doesn't break any tests.

#### Do we need any specific form for testing your changes? If so, please attach one.
Defined in _[fieldlist-focus.xlsx](?)_ adapted from _[all-widgets-fieldlist.xlsx](https://github.com/opendatakit/collect/files/3092422/all-widgets-fieldlist.xlsx)_ 

#### Does this change require updates to documentation? If so, please file an issue [here]( https://github.com/getodk/docs/issues/new) and include the link below.
No?

#### Before submitting this PR, please make sure you have:
- [x] run `./gradlew checkAll` and confirmed all checks still pass OR confirm CircleCI build passes and run `./gradlew connectedDebugAndroidTest` locally.
- [x] verified that any code or assets from external sources are properly credited in comments and/or in the [about file](https://github.com/getodk/collect/blob/master/collect_app/src/main/assets/open_source_licenses.html).
- [x] verified that any new UI elements use theme colors. [UI Components Style guidelines](https://github.com/getodk/collect/blob/master/docs/CODE-GUIDELINES.md#ui-components-style-guidelines)

.  

