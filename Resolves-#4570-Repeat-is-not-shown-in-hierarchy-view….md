Please note that I've also updated the PR as follows.
- In `FormHierarchyActivity`, `refreshView` has been lightly reworked to make the logic clearer.
- In `FormHierarchyTest`, `empty_first_repeat` (just a placeholder for a more descriptive name) has been extended to check inside the group picker.
- In _empty_first_repeat.xml_ the choice list has been truncated to simplify debugging.
#
Hi @seadowg, an overview as promised of the issue and my proposed resolution. 

In `FormHierarchyActivity`, when `refreshView` hits `EVENT_REPEAT` it is ready to add a `HierarchyElement` for one of two cases.

- _A_ (the default) if the repeat is the first in its group, display the group details; or
- _B_ (set by `shouldShowRepeatGroupPicker()`) display the repeat in a picker view.

Before proceeding either way, `refreshView` checks if the repeat is empty. If it is,
- in case _A_, the current logic assumes that if the first repeat in a group is empty, any subsequent repeats will be as well so the whole group should be skipped. 
- in case _B_ it should clearly skip the empty repeat which has no content to display or edit. 

Issue #4570 arises from the corner case of _A_ where repeats derive from a multiple select. Even if the first repeat is empty, some of those following will not be - the group should definitely be displayed. 

For this PR the existing logic is refined such that the first repeat is never skipped even when empty, so its group is always displayed. The unlikely case that all repeats in a group are empty simply results in a harmless (and maybe expressive) empty picker. 

#
Closes #4570?

#### What has been done to verify that this works as intended?
Tested manually and with new test added to `FormHierarchyTest` (`empty_first_repeat` is a placeholder name, help needed for a suitable final one).

#### Why is this the best possible solution? Were any other approaches considered?
Trivial fix to ensure that
- repeats appear in hierarchy even if the first is empty
- relevant repeats are nonetheless listed correctly 

#### How does this change affect users? Describe intentional changes to behavior and behavior that could have accidentally been affected by code changes. In other words, what are the regression risks?
Somewhat to my surprise, doesn't show any regression when tested before and after with `testDebug` and `connectedDebugAndroidTest`.

#### Do we need any specific form for testing your changes? If so, please attach one.
[This form](https://github.com/getodk/collect/files/6906648/empty_first_repeat.xlsx) generates _empty_first_repeat.xml_ as committed. 

#### Does this change require updates to documentation? If so, please file an issue [here]( https://github.com/getodk/docs/issues/new) and include the link below.
No, behaviour is now as expected.

#### Before submitting this PR, please make sure you have:
- [x] run `./gradlew checkAll` and confirmed all checks still pass OR confirm CircleCI build passes and run `./gradlew connectedDebugAndroidTest` locally.
- [x] verified that any code or assets from external sources are properly credited in comments and/or in the [about file](https://github.com/getodk/collect/blob/master/collect_app/src/main/assets/open_source_licenses.html).
- [x] verified that any new UI elements use theme colors. [UI Components Style guidelines](https://github.com/getodk/collect/blob/master/CONTRIBUTING.md#ui-components-style-guidelines)