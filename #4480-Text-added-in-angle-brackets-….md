Resolves #4480

#### What has been done to verify that this works as intended?
Tested manually using [text4480.xlsx](https://docs.google.com/spreadsheets/d/1Rdga_7J6okB9NWY2iXYn-oWftF_AGb6G/edit)

#### Why is this the best possible solution? Were any other approaches considered?
As described in [the docs](https://docs.getodk.org/form-styling/?highlight=markdown#inline-html), Collect supports Markdown/inline HTML in text destined for display, so that in `HierarchyListAdapter`, `onBindViewHolder` treats the `secondaryText` of `HierarchyElement` as HTML. 

Thus in the test form, text within <> 
- if arbitrary as in _test1_ is discarded 
- if defining valid markup as in _test2_ is rendered appropriately

This has to be wrong when the text is actually that of a question answer, which as pointed out by @mmarciniak90 is stored correctly as entered.

However the fix is easy - when the `Type` of the element is `QUESTION`, just use the text as is. 

#### How does this change affect users? Describe intentional changes to behavior and behavior that could have accidentally been affected by code changes. In other words, what are the regression risks?
Bug as described in issue has been removed. Only possible regression would be in tests that depend on rendering of answers. 

#### Do we need any specific form for testing your changes? If so, please attach one.
Developed and tested with [text4480.xlsx](https://docs.google.com/spreadsheets/d/1Rdga_7J6okB9NWY2iXYn-oWftF_AGb6G/edit) with defaults that reproduce the issue. 

#### Does this change require updates to documentation? If so, please file an issue [here]( https://github.com/getodk/docs/issues/new) and include the link below.
No?

#### Before submitting this PR, please make sure you have:
- [x] run `./gradlew checkAll` and confirmed all checks still pass OR confirm CircleCI build passes and run `./gradlew connectedDebugAndroidTest` locally.
- [x] verified that any code or assets from external sources are properly credited in comments and/or in the [about file](https://github.com/getodk/collect/blob/master/collect_app/src/main/assets/open_source_licenses.html).
- [x] verified that any new UI elements use theme colors. [UI Components Style guidelines](https://github.com/getodk/collect/blob/master/docs/CODE-GUIDELINES.md#ui-components-style-guidelines)

