https://github.com/getodk/collect/issues/3027

## Design notes

### Use cases

### Hierarchy to form entry
`FormHierarchyActivity`  `onQuestionClicked`

`ODKView` `setFocus`

`FormController` `fieldListActiveIndex`
### Form entry back to hierarchy
`FormEntryMenuDelegate` `onOptionsItemSelected`

`item.getItemId() == R.id.menu_goto`

### Scrolling through form entry
### Interaction in form entry



`FormEntryMenuDelegate` `onOptionsItemSelected`

`item.getItemId() == R.id.menu_goto`