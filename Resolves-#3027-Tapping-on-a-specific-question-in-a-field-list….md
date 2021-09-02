https://github.com/getodk/collect/issues/3027

## Design notes

### Use cases

- hierarchy to form entry
- form entry back to hierarchy
- scrolling through form entry
- interaction in form entry

`FormHierarchyActivity`  `onQuestionClicked`

`ODKView` `setFocus`

`FormController` `fieldListActiveIndex`

`FormEntryMenuDelegate` `onOptionsItemSelected`

`item.getItemId() == R.id.menu_goto`