https://github.com/getodk/collect/issues/3027

## Design notes
Key enabling change - 
`FormController` `fieldListActiveIndex`
`setFieldListActiveIndex`

`getFieldListActiveIndex` can be set with parameter `andClear` to reset `fieldListActiveIndex`. This clearly makes a NPE possible, but this seems preferable to the likelihood (which did actually occur) of an obscure bug caused by `getFieldListActiveIndex` returning a valid but stale value. 

### Hierarchy to form entry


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