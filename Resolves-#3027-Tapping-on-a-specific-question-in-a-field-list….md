
## Design notes
Once the use case detailed by @lognaturel in #3027 has been addressed as 
described in 'Hierarchy to form entry' below, others become hard to miss. 

So this PR actually proposes several distinct improvements, each of which relies on the core improvement described below to address a further use case.  

Since the PR is submitted as a draft, I've left the development `enum` `_UpdateStage` in `FormController`. The references to its members in the update classes make it easy to progressively switch the new features on and off.

### Core improvement
At the heart of the issue raised in #3027 is a quirk of `FormEntryActivity` - when it indexes up to a field-list group it doesn't then index into the questions within the group. 

I've worked around this by adding to `FormController` a `fieldListActiveIndex` field, which can be used to record the `FormIndex` of a question within a field-list. Such an index can then be passed between `FormHierarchyActivity` and elements constructed within  `FormEntryActivity` such as `ODKView`, `FormEntryMenuDelegate` and `QuestionWidget`.

Its setter `setFieldListActiveIndex` is obvious. Less obvious is that 
`getFieldListActiveIndex` resets `fieldListActiveIndex` by default, which minimises the chance (which has in fact occurred) of an obscure bug caused by a valid but stale value. 

### Testing
Each of the use cases described below is tested in its own member of the new `FieldListSelectionTest` (in addition of course to extensive manual testing during development).

### Hierarchy to form entry 
_When a field-list question is selected in the hierarchy, it isn't scrolled to in form entry - and may even be off the screen._

In `FormHierarchyActivity`, `onQuestionClicked` now calls `setFieldListActiveIndex` with the `index` parameter. Then in `ODKView`, `setFocus` calls `getFieldListActiveIndex` and scrolls with focus to the appropriate question widget. 

Tested in `questionSelectedInHierarchyIsScrolledToInFormEntry`

### Form entry back to hierarchy
_The selected question is scrolled to with focus, but returning from form entry to the hierarchy doesn't retrace the previous selection steps._

In `FormEntryMenuDelegate`, when `onOptionsItemSelected` gets to `menu_goto` it can retrieve with `getFieldListActiveIndex` the index for the current question (in whichever way set - see other use cases) and adjust the model index appropriately. The hierarchy then opens at the lowest possible level, thus retracing the selection steps.  

Tested in `formEntryToHierarchyRetracesQuestionSelectionSteps`.

### Scrolling through form entry
_If the user scrolls up and down and then clicks Go to Prompt, the hierarchy view  doesn't display an appropriate question._

The fix to this is more complicated, starting in `SwipeHandler` where in `onScroll` a `Timer` and `TimerTask` wait for scrolling to stop before calling the new `onViewScrolled` in `ODKView`. This takes a guess at the latest focus of the user's attention by calling `setFieldListActiveIndex` for the first question where the top label is  least partially visible. 

Tested in `scrollingInFormEntrySelectsQuestionInHierarchy`.

### Interaction in form entry
_As well as scrolling between questions, the user may interact with a fresh question within those currently visible; this should change the selection in the hierarchy._

Though not a complex use case, this does imply changes to potentially all widgets. However even where such a change has not been made, the other improvements will still work fine so the user may well not notice what's missing. 

For each widget a suitable minimal interaction must trigger a call to `setFieldListActiveIndex` in `QuestionWidget`, which passes the question's `FormIndex` to `setFieldListActiveIndex` in `FormController` as described in 'Core improvement' above. The widgets for the questions in the test form provide worked examples; for almost all of them this just requires an extra line of code in the right place, though my solution for `StringWidget` is a terrible kludge. 

Tested in `interactionInFormEntrySelectsQuestionInHierarchy`.
