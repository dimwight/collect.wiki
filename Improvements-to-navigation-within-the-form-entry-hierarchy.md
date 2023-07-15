Addresses #3027[ and its implications].

#### What has been done to verify that this works as intended?
In addition to manual testing during development, 
[each of the use cases described below is ] tested in new `FieldListSelectionTest`.

#### Why is this the best possible solution? Were any other approaches considered?
Seems a simple way to address this rather hoary issue, see 'Design notes' below.

#### How does this change affect users? Describe intentional changes to behavior and behavior that could have accidentally been affected by code changes. In other words, what are the regression risks? 
Behaviour should be more intuitive than currently. May break tests that assume current behaviour?

#### Do we need any specific form for testing your changes? If so, please attach one.

Defined in _[fieldListSelection.xlsx](https://docs.google.com/spreadsheets/d/12TGplLbMvi9zyKsizGzPJIPAzqgkFQLj/edit?usp=drivesdk&ouid=113066539177516330996&rtpof=true&sd=true)_

#### Does this change require updates to documentation? If so, please file an issue [here]( https://github.com/getodk/docs/issues/new) and include the link below.
No?

#### Before submitting this PR, please make sure you have:
- [x] run `./gradlew checkAll` and confirmed all checks still pass OR confirm CircleCI build passes and run `./gradlew connectedDebugAndroidTest` locally.
- [x] verified that any code or assets from external sources are properly credited in comments and/or in the [about file](https://github.com/getodk/collect/blob/master/collect_app/src/main/assets/open_source_licenses.html).
- [x] verified that any new UI elements use theme colors. [UI Components Style guidelines](https://github.com/getodk/collect/blob/master/docs/CODE-GUIDELINES.md#ui-components-style-guidelines)

## Design notes
Once the use case detailed by @lognaturel in #3027 has been addressed as 
described in [Hierarchy to form entry ](#hierarchy-to-form-entry) below, others become hard to miss. 

So this PR actually proposes several distinct improvements, which all leverage the [Core improvement](#core-improvement) described below.  

Since the PR is submitted as a draft, I've left the development `enum` `Dev3027` in `?FormHierarchyActivity`. The references in the update classes make it easy to progressively switch the new features on and off.

### Core improvement
At the heart of the issue raised in #3027 is a quirk of `FormEntryActivity` - when it indexes into a field-list group it doesn't then index into the questions within the group. 

I've worked around this by adding to `?FormHierarchyActivity` the static field `fieldListActiveIndex`, which can be used to record the `FormIndex` of a question within a field-list. Such an index can then be passed between `FormHierarchyActivity` and elements constructed within  `FormEntryActivity` such as `ODKView`, `FormEntryMenuDelegate` and `QuestionWidget`.

Its setter `setFieldListActiveIndex` is obvious. Less obvious is that 
`getFieldListActiveIndex` resets `fieldListActiveIndex` by default, which minimises the chance of an obscure bug caused by a stale value. 

### Hierarchy to form entry 
_When a field-list question is selected in the hierarchy, it isn't scrolled to in form entry - and may not even be visible._

In `FormHierarchyActivity`, `onQuestionClicked` now calls `setFieldListActiveIndex` with the `index` parameter. Then in `ODKView`, `setFocus` calls `getFieldListActiveIndex` and scrolls with focus to the appropriate question widget. 

Tested in `questionSelectedInHierarchyIsScrolledToInFormEntry`

### Form entry back to hierarchy
_Even if a selected question is scrolled to with focus, returning from form entry to the hierarchy doesn't retrace the previous selection steps._

In `FormEntryMenuDelegate`, when `onOptionsItemSelected` gets to `menu_goto` it can retrieve with `getFieldListActiveIndex` the index for the current question (in whichever way set - see other use cases) and adjust the model index appropriately. The hierarchy then opens at the lowest level, thus retracing the selection steps.  

Tested in `formEntryToHierarchyRetracesQuestionSelectionSteps`.

### Scrolling through form entry
_If the user scrolls up and down and then clicks Go To, the hierarchy view doesn't display an appropriate question._

The fix to this is more complicated, starting in `SwipeHandler` where in `GestureListener.onScroll` a `Timer` and `TimerTask` wait for scrolling to stop before calling the new `onViewScrolled` in `ODKView`. This takes a guess at the latest focus of the user's attention by calling `setFieldListActiveIndex` for the first question where the top label is at least partially visible. 

Tested in `scrollingInFormEntrySelectsQuestionInHierarchy`.

### Interaction in form entry
_As well as scrolling between questions, the user may interact with a fresh question within those currently visible; this should change the selection in the hierarchy._

Though not a complex use case, this does imply changes to potentially all widgets. However even where such a change has not been made, the other improvements will still work fine so the user may well not notice what's missing. 

For each widget a suitable minimal interaction must trigger a call to `setFieldListActiveIndex` in `QuestionWidget`, which passes the question's `FormIndex` to `setFieldListActiveIndex` in `JavaRosaFormController` as described at [Core improvement](#core-improvement) above. The widgets for the questions in the test form provide worked examples that each add only an extra line or two of code. 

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
