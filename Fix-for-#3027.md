Addresses #3027.

#### What has been done to verify that this works as intended?
In addition to manual testing during development, tested in new `FieldListSelectionTest`.

#### Why is this the best possible solution? Were any other approaches considered?
Seems a simple way to address this rather hoary issue, see 'Design notes' below.

#### How does this change affect users? Describe intentional changes to behavior and behavior that could have accidentally been affected by code changes. In other words, what are the regression risks? 
Behaviour should be more intuitive than currently. ?Doesn't break any tests that assume current behaviour

#### Do we need any specific form for testing your changes? If so, please attach one.

Defined in _[fieldListSelection.xlsx](?)_

#### Does this change require updates to documentation? If so, please file an issue [here]( https://github.com/getodk/docs/issues/new) and include the link below.
No?

#### Before submitting this PR, please make sure you have:
- [x] run `./gradlew checkAll` and confirmed all checks still pass OR confirm CircleCI build passes and run `./gradlew connectedDebugAndroidTest` locally.
- [x] verified that any code or assets from external sources are properly credited in comments and/or in the [about file](https://github.com/getodk/collect/blob/master/collect_app/src/main/assets/open_source_licenses.html).
- [x] verified that any new UI elements use theme colors. [UI Components Style guidelines](https://github.com/getodk/collect/blob/master/docs/CODE-GUIDELINES.md#ui-components-style-guidelines)

## Design notes
The use case detailed by @lognaturel in #3027 has been addressed as 
described in [Hierarchy to form entry](#hierarchy-to-form-entry), which leverages the [Core improvement](#core-improvement) described below.  

### Core improvement
At the heart of the issue raised in #3027 is a quirk of `FormEntryActivity` - when it indexes into a field-list group it doesn't then index into the questions within the group. 

I've worked around this by adding to `FormHierarchyActivity` the static field `activeIndex`, which can be used to record the `FormIndex` of a question within a field-list. Such an index can then be passed between `FormHierarchyActivity` and `ODKView`.

Its setter `setActiveIndex` is obvious. ?Less obvious is that 
`getActiveIndex` resets `fieldListActiveIndex` by default, which minimises the chance of an obscure bug caused by a stale value. 

### Hierarchy to form entry 
_When a field-list question is selected in the hierarchy, it isn't scrolled to in form entry - and may not even be visible._

In `FormHierarchyActivity`, `onQuestionClicked` now calls `setActiveIndex` with the `index` parameter. Then in `ODKView`, `setFocus` calls `getActiveIndex` and scrolls with focus to the appropriate question widget. 

Tested in `questionSelectedInHierarchyIsScrolledToInFormEntry`

Tested in `interactionInFormEntrySelectsQuestionInHierarchy`.

#### FormHierarchyTest

Fixed`A3_deletingLastGroupShouldNotBreakHierarchy` debugs but fails? 

`repeatGroupsShouldBeVisibleAsAppropriate`

#### DeletingRepeatGroupsTest - fails B0
`A0_requestingDeletionOfAllRepeatsInHierarchyStartingFromIndexThatWillBeDeleted_shouldBringAUserToTheFirstRelevantQuestionBeforeTheGroup` and 
`B0_requestingDeletionOfAllRepeatsWithFieldListInHierarchyStartingFromIndexThatWillNotBeDeleted_shouldBringAUserBackToTheSameIndex` both pass at `STAGE_3`

#### FieldListUpdateTest - passes A0

`A0_selectionChangeAtOneCascadeLevelWithMinimalAppearance_ShouldUpdateNextLevels` passes at `STAGE_3`. 

### Testing 
To define the tests listed above, `FieldListSelectionTest` depends In `FormEntryPage` on new `flingUpAndWait`; and in `Page` on new `assertTextIsDisplayed`. 

For ease of management I've 
- moved tests listed as failed to the top of the file
- prefixed them with _a__, _a__...
- annotated the prefix with _0_ for existing[, _3/4_ for the `Stages3027` stage
- prefixed the code with a call to `Stages3027.setStage` for individual testing]

- LikertTest

onlyOneRemainsClicked

- FillBlankFormTest

groups_shouldBeVisibleInHierarchyView

hierachyView_shouldNotChangeAfterScreenRotation

question_ShouldBeVisibleOnTheTopOfHierarchy
