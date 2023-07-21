Addresses #3027.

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

## Design notes
The use case detailed by @lognaturel in #3027 has been addressed as 
described in [Hierarchy to form entry](#hierarchy-to-form-entry) below, which leverages the [Core improvement](#core-improvement).  

### Core improvement
At the heart of the issue raised in #3027 is a limitation of `FormFillingActivity` - when it indexes into a field list group it doesn't then index into the questions within the group. 

Not knowing if there might be a respectable fix for this issue,
I've worked around it by adding to `FormHierarchyActivity` the static field `fieldlistFocusIndex`, which can be used to record the `FormIndex` of the question within a field list that should display the focus. This index can then be passed between `FormHierarchyActivity` and `ODKView`.

### Hierarchy to form entry 
_When a field list question is selected in the hierarchy, it isn't scrolled to in the widget list - and may not even be visible._

In `FormHierarchyActivity`, `onQuestionClicked` now calls `setFieldlistFocusIndex` with the `index` parameter. Then in `ODKView`, `setFocus` calls `getFieldlistFocusIndex` and scrolls with focus to the appropriate question widget. 

Tested by `questionSelectedInHierarchyIsScrolledToInFieldlist` in `FieldlistFocusTest`.

