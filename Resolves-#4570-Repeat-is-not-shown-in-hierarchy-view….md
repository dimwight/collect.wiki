Intended to close #4570

#### What has been done to verify that this works as intended?
Tested manually and with new test added to `FormHierarchyTest` (`empty_first_repeat` is a placeholder name, help needed for a suitable final one).

#### Why is this the best possible solution? Were any other approaches considered?
Trivial fix to ensure that
- repeats appear in hierarchy even if the first is empty
- relevant repeats are nonetheless listed correctly 

#### How does this change affect users? Describe intentional changes to behavior and behavior that could have accidentally been affected by code changes. In other words, what are the regression risks?
Somewhat to my surprise, doesn't show any regression when tested before and after with **testDebug** and **connectedDebugAndroidTest**.

#### Do we need any specific form for testing your changes? If so, please attach one.
[This form](https://github.com/getodk/collect/files/6906392/empty_first_repeat.xlsx) generates _empty_first_repeat.xml_ as committed. 

#### Does this change require updates to documentation? If so, please file an issue [here]( https://github.com/getodk/docs/issues/new) and include the link below.
No, behaviour is now as expected.

#### Before submitting this PR, please make sure you have:
- [x] run `./gradlew checkAll` and confirmed all checks still pass OR confirm CircleCI build passes and run `./gradlew connectedDebugAndroidTest` locally.
- [x] verified that any code or assets from external sources are properly credited in comments and/or in the [about file](https://github.com/getodk/collect/blob/master/collect_app/src/main/assets/open_source_licenses.html).
- [x] verified that any new UI elements use theme colors. [UI Components Style guidelines](https://github.com/getodk/collect/blob/master/CONTRIBUTING.md#ui-components-style-guidelines)