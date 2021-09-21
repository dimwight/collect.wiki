https://github.com/getodk/collect/issues/3027

## Design notes
A quirk of `FormEntryView` is that when it hits a field-list group it doesn't then index into the questions within the group. 

I've worked around this by adding to `FormController` a `fieldListActiveIndex` field, which can be used to record an index within a field-list group that can then be passed between `FormHierarchyActivity` and `FormEntryView` activities.

Its setter `setFieldListActiveIndex` is obvious. Less obvious is that 
`getFieldListActiveIndex` resets `fieldListActiveIndex` by default, which minimises the chance (which has in fact occurred) of an obscure bug caused by a valid but stale value. 

Once the use case so clearly detailed by @lognaturel in #3027 has been addressed as below, others become hard to miss. 

### Use case 1 - Hierarchy to form entry 
_When in the hierarchy view a question in a field-list is tapped , when the list opens the selected question doesn't get the focus (and may even be off the screen)._
In `FormHierarchyActivity`, `onQuestionClicked` now calls `setFieldListActiveIndex` with the `index` parameter. Then in `ODKView`, `setFocus` calls `getFieldListActiveIndex` and gives focus to the appropriate question widget. 

### Use case 2 - Form entry back to hierarchy
_Having successfully focused on a question, returning to `FormHierarchyActivity` doesn't retrace your previous steps. _

In `FormEntryMenuDelegate`, when `onOptionsItemSelected` gets to `menu_goto` it can retrieve with `getFieldListActiveIndex` the index for the current question (in whichever way set - see cases 1, 3, 4) and adjust the model index appropriately. 

### Use case 3 - Scrolling through form entry
_If the user scrolls up and down then clicks _Go to Prompt_, the view created by_
_`FormHierarchyActivity` doesn't reflect this change in attention. _

The fix to this is more complicated, starting in `SwipeHandler` where in `onScroll` a `Timer` and `TimerTask` wait for scrolling to stop before calling the new `onViewScrolled` in `ODKView`. This takes a guess at the latest focus of the user's attention by calling `setFieldListActiveIndex` for the first question where the top label is  least partially visible. 
### Use case 4 - Interaction in form entry



`FormEntryMenuDelegate` `onOptionsItemSelected`

`item.getItemId() == R.id.menu_goto`