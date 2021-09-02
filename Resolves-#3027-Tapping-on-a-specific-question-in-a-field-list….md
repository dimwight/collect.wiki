https://github.com/getodk/collect/issues/3027

## Design notes
An oddity of `FormEntryView` is that when it indexes to a field-list group it doesn't then index into the questions within it. 

All resolutions depend on the addition to `FormController` of a `fieldListActiveIndex` field, which provides for an index to be passed between `FormHierarchyActivity` and `FormEntryView` activities.

Once the use case detailed in #3027 has been addressed as below, some others become apparent. 



`setFieldListActiveIndex`

`getFieldListActiveIndex` can be set with parameter `andClear` to reset `fieldListActiveIndex`. This clearly makes a NPE possible, but this seems preferable to the likelihood (which did actually occur) of an obscure bug caused by `getFieldListActiveIndex` returning a valid but stale value. 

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