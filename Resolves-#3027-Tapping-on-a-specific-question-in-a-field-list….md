https://github.com/getodk/collect/issues/3027

## Design notes
Once the use case so clearly detailed by @lognaturel in #3027 has been addressed as 
'Use Case 1' below, others become hard to miss. 

So this PR actually proposes several distinct improvements, each of which addresses a further use case and relies on the core improvement described immediately below.

### The core improvement
At the heart of the immediate issue raised in #3027 is a quirk of `FormEntryActivity` - when it indexes up to a field-list group it doesn't then index into the questions within the group. 

I've worked around this by adding to `FormController` a `fieldListActiveIndex` field, which can be used to record the `FormIndex` of a question within a field-list group. Such an index can then be passed between `FormHierarchyActivity` and elements constructed within  `FormEntryActivity` such as `ODKView`, `FormEntryMenuDelegate` and `QuestionWidget`.

Its setter `setFieldListActiveIndex` is obvious. Less obvious is that 
`getFieldListActiveIndex` resets `fieldListActiveIndex` by default, which minimises the chance (which has in fact occurred) of an obscure bug caused by a valid but stale value. 

### Use case 1 - Hierarchy to form entry 
_When a field-list question is selected in the hierarchy view, it doesn't get the focus in the form entry view (and may even be off the screen)._

In `FormHierarchyActivity`, `onQuestionClicked` now calls `setFieldListActiveIndex` with the `index` parameter. Then in `ODKView`, `setFocus` calls `getFieldListActiveIndex` and gives focus to the appropriate question widget. 

### Use case 2 - Form entry back to hierarchy
_The selected question gets the focus, but returning to the hierarchy view doesn't retrace your previous steps._

In `FormEntryMenuDelegate`, when `onOptionsItemSelected` gets to `menu_goto` it can retrieve with `getFieldListActiveIndex` the index for the current question (in whichever way set - see cases 1, 3, 4) and adjust the model index appropriately. 

### Use case 3 - Scrolling through form entry
_If the user scrolls up and down then clicks _Go to Prompt_, the hierarchy view  doesn't select an appropriate question. _

The fix to this is more complicated, starting in `SwipeHandler` where in `onScroll` a `Timer` and `TimerTask` wait for scrolling to stop before calling the new `onViewScrolled` in `ODKView`. This takes a guess at the latest focus of the user's attention by calling `setFieldListActiveIndex` for the first question where the top label is  least partially visible. 
### Use case 4 - Interaction in form entry



`FormEntryMenuDelegate` `onOptionsItemSelected`

`item.getItemId() == R.id.menu_goto`