https://github.com/getodk/collect/issues/3027

## Design notes
An quirk of `FormEntryView` is that when it hits a field-list group it doesn't then index into the questions within the group. 

I've worked around this by adding to `FormController` a `fieldListActiveIndex` field, which can be used to record an index within a field-list group that can then be passed between `FormHierarchyActivity` and `FormEntryView` activities.

Its setter `setFieldListActiveIndex` is obvious, less obvious is that `andClear` passed to `getFieldListActiveIndex` can reset `fieldListActiveIndex`. Though this makes possible a `null` return, this seems to me preferable to the potential (which did actually occur) for an obscure bug caused by return of a valid but stale value. 

Once the use case detailed in #3027 has been addressed as below, others become apparent. 

### Use case 1 - Hierarchy to form entry 
In `FormHierarchyActivity`, `onQuestionClicked` now calls `setFieldListActiveIndex` with the `index` parameter. Then in `ODKView`, `setFocus` can call `getFieldListActiveIndex` and give focus to the appropriate question widget. 

### Use case 2 - Form entry back to hierarchy
Sorting out out the basic use case only makes it more obvious that having successfully focused on a question, returning to `FormHierarchyActivity` doesn't retrace your previous steps. However in `FormEntryMenuDelegate`, when `onOptionsItemSelected` gets to `item.getItemId() == R.id.menu_goto` it can retrieve the index for the current question (in whichever way set - see cases 1, 3, 4) and adjust the model index appropriately. 

### Use case 3 - Scrolling through form entry
And what if the user scrolls up and down before clicking _Go to Prompt_, but `FormHierarchyActivity` doesn't respond to this change in attention? The fix to this is more complicated, starting in `SwipeHandler` where in `onScroll` a `Timer` and `TimerTask` wait for scrolling to stop before calling the new `onViewScrolled` in `ODKView`. This takes a guess at the focus of the user's attention by calling `setFieldListActiveIndex` for the first question where the top label is [at least partially|fully] visible. 
### Use case 4 - Interaction in form entry



`FormEntryMenuDelegate` `onOptionsItemSelected`

`item.getItemId() == R.id.menu_goto`