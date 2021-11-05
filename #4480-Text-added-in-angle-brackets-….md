Resolves #4480

#### What has been done to verify that this works as intended?
Tested manually using [text4480.xlsx](https://github.com/getodk/collect/files/7486160/text4480.xlsx)

#### Why is this the best possible solution? Were any other approaches considered?
As described in [the docs](https://docs.getodk.org/form-styling/?highlight=markdown#inline-html), Collect supports inline HTML in label text. 

Thus in `HierarchyListAdapter`, `onBindViewHolder` currently treats _any_ `secondaryText` of `HierarchyElement` as HTML, including answer text. 

So in the test form answers, text within <> 
- if arbitrary as in _test1_ is discarded 
- if defining valid markup as in _test2_ is rendered to suit

This has to be wrong when the text is not for a label that of an answer. As pointed out by @mmarciniak90, answer text is stored, and should therefore be rendered, as entered.

The fix is easy - when the `Type` of the element is `QUESTION`, render `secondaryText` as is. 

#### How does this change affect users? Describe intentional changes to behavior and behavior that could have accidentally been affected by code changes. In other words, what are the regression risks?
Bug as described in issue has been removed. Only possible regression would be in tests that depend on rendering of answers. 

#### Do we need any specific form for testing your changes? If so, please attach one.
Developed and tested with [text4480.xlsx](https://github.com/getodk/collect/files/7486160/text4480.xlsx) which defines defaults that reproduce the issue. 

#### Does this change require updates to documentation? If so, please file an issue [here]( https://github.com/getodk/docs/issues/new) and include the link below.
No?

#### Before submitting this PR, please make sure you have:
- [x] run `./gradlew checkAll` and confirmed all checks still pass OR confirm CircleCI build passes and run `./gradlew connectedDebugAndroidTest` locally.
- [x] verified that any code or assets from external sources are properly credited in comments and/or in the [about file](https://github.com/getodk/collect/blob/master/collect_app/src/main/assets/open_source_licenses.html).
- [x] verified that any new UI elements use theme colors. [UI Components Style guidelines](https://github.com/getodk/collect/blob/master/docs/CODE-GUIDELINES.md#ui-components-style-guidelines)