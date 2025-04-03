
Fixes #6445

#### Why is this the best possible solution? Were any other approaches considered?
Obvious code improvement seems to fix issue. 

#### How does this change affect users? Describe intentional changes to behavior and behavior that could have accidentally been affected by code changes. In other words, what are the regression risks?
None?

#### Do we need any specific form for testing your changes? If so, please attach one.
Issue form [selects new.xlsx.txt](https://github.com/user-attachments/files/17308219/selects.new.xlsx.txt) and single image  [a.png.txt](https://github.com/user-attachments/files/17308241/a.png.txt) demonstrate issue and fix.

#### Does this change require updates to documentation? If so, please file an issue [here]( https://github.com/getodk/docs/issues/new) and include the link below.
No.

#### Before submitting this PR, please make sure you have:
- [ ] added or modified tests for any new or changed behavior

If this needs a test I'd welcome advice on a class to start from or add to. 
- [x] run `./gradlew connectedAndroidTest` (or `./gradlew testLab`) and confirmed all checks still pass
- [x] added a comment above any new strings describing it for translators
- [x] added any new strings with date formatting to `DateFormatsTest`
- [x] verified that any code or assets from external sources are properly credited in comments and/or in the [about file](https://github.com/getodk/collect/blob/master/collect_app/src/main/assets/open_source_licenses.html).
- [x] verified that any new UI elements use theme colors. [UI Components Style guidelines](https://github.com/getodk/collect/blob/master/docs/CODE-GUIDELINES.md#ui-components-style-guidelines)
