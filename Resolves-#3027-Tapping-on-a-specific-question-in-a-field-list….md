https://github.com/getodk/collect/issues/3027

## Design notes
An quirk of `FormEntryView` is that when it hits a field-list group it doesn't then index into the questions within it. 

I've worked around this by adding to `FormController` a `fieldListActiveIndex` field, which can be used to record an index within the field-list, which can then be passed between `FormHierarchyActivity` and `FormEntryView` activities.

Its setter `setFieldListActiveIndex` is obvious. Less obvious is that parameter `andClear` passed to `getFieldListActiveIndex` can will reset `fieldListActiveIndex`. Though this makes possible a NPE, this this seems to me preferable to the likelihood (which did actually occur) of an obscure bug caused by return of a valid but stale value. 


Once the use case detailed in #3027 has been addressed as below, some others become apparent. 






### Hierarchy to form entry (original use case)
In `FormHierarchyActivity`, `onQuestionClicked` now calls `setFieldListActiveIndex` with its `index` parameter. 

Then in `ODKView`, `setFocus` can call 
`getFieldListActiveIndex`


### Form entry back to hierarchy
`FormEntryMenuDelegate` `onOptionsItemSelected`
`item.getItemId() == R.id.menu_goto`

### Scrolling through form entry
### Interaction in form entry



`FormEntryMenuDelegate` `onOptionsItemSelected`

`item.getItemId() == R.id.menu_goto`