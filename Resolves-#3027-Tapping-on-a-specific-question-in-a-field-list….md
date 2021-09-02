https://github.com/getodk/collect/issues/3027

## Design notes

### Use cases

### Hierarchy to form entry
`FormController` `fieldListActiveIndex`
`setFieldListActiveIndex`
`getAndClearFieldListActiveIndex`

`FormHierarchyActivity`  `onQuestionClicked`
`setFieldListActiveIndex`

`ODKView` `setFocus`
`getAndClearFieldListActiveIndex`


### Form entry back to hierarchy
`FormEntryMenuDelegate` `onOptionsItemSelected`

`item.getItemId() == R.id.menu_goto`

### Scrolling through form entry
### Interaction in form entry



`FormEntryMenuDelegate` `onOptionsItemSelected`

`item.getItemId() == R.id.menu_goto`