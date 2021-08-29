Resolves #4500 

This documents a revision of #4712 now closed.

#### What has been done to verify that this works as intended?
Tested with new `SelectOneResetTest`.

#### Why is this the best possible solution? Were any other approaches considered?
See design notes below.

#### How does this change affect users? Describe intentional changes to behavior and behavior that could have accidentally been affected by code changes. In other words, what are the regression risks?
Improvement to behaviour from user perspective. 
No apparent regression risks. 

#### Do we need any specific form for testing your changes? If so, please attach one.
_[selectOneReset.zip](https://github.com/getodk/collect/files/6854731/selectOneReset.zip)_

#### Does this change require updates to documentation? If so, please file an issue [here]( https://github.com/getodk/docs/issues/new) and include the link below.
Perhaps form design advice could specify the benefits and limitations of the improved behaviour?

#### Before submitting this PR, please make sure you have:
- [x ] run `./gradlew checkAll` and confirmed all checks still pass OR confirm CircleCI build passes and run `./gradlew connectedDebugAndroidTest` locally.
- [x ] verified that any code or assets from external sources are properly credited in comments and/or in the [about file](https://github.com/getodk/collect/blob/master/collect_app/src/main/assets/open_source_licenses.html).
- [x ] verified that any new UI elements use theme colors. [UI Components Style guidelines](https://github.com/getodk/collect/blob/master/CONTRIBUTING.md#ui-components-style-guidelines)

-----
# Design notes
A lot of stuff here, as both [the issue](https://github.com/getodk/collect/issues/4500) and the proposed resolution have turned out to be quite complex - though the resolution has been progressively simplified in revisions of this PR. 

## The issue
A shout out to @aurdipas for a [form](https://github.com/getodk/collect/files/6246387/Entrevista_Nacimientos_Etnicos_filtro.xlsx) that demonstrates clearly the undesired behaviour of selects with fast external itemsets. 
- Most obviously, answers for cascades using fast external itemsets don't reset (or at best not immediately) when preceding members are updated, in constrast to their behaviour with internal itemsets. 

- This behaviour is most glaringly apparent with minimal appearances, especially in field lists - plain select widgets do reset when they can’t match an existing value in their current choices.

Desirable if less obvious behaviours also implied by the form are that

- Members should reset even when unrelated fields are interpolated in the cascade.
- Members hidden by an interpolated select when non-relevant should be reset once unhidden.

And all this should work inside groups and especially field lists; the hierarchy views should be reset immediately upon each change.

Not only may the current behaviour confuse the user, it permits saving of incoherent data.

So a resolution to this issue must focus on resetting the answers for a complete cascade, rather than just ensuring that widgets reset when rendered. 

## The resolution

#### Preparatory changes 
_Unchanged as of this revision_

`clearFollowingItemsetWidgets` in `SelectOneWidget`
 sort of resets succeding cascade members, but hitherto there’s been no equivalent in `SelectOneMinimalWidget`. 

So to start with I recycled `clearFollowingItemsetWidgets`:
- Pulled it up to `ItemsWidget`
- Called it from `SelectOneMinimalWidget` by analogy with `SelectOneWidget`

#### Widget sequences (one per view)
_Updated in this revision_

`SelectOneWidgetUtils` now has `checkFastExternalCascade`, called (for now) from a stub `clearFollowingItemsetWidgets` and itself calling the private `doCascadeCheck`.

This last method extends the algorithm from the current `clearFollowingItemsetWidgets` by
- detecting fast external cascade members from their query strings
- quitting at a non-question or on encountering a new cascade
- skipping interpolated questions - including unrelated selects as in the issue form

Like the code it derives from, it has the helpful side-effect of resetting questions that are about to be hidden by an interpolated select.

#### Field lists
_Updated in this revision_

The new `checkFastExternalCascade` aborts silently when the cascade is in a field list as in the issue form; in `FormEntryActivity`, `updateFieldListQuestions` currently resets only the next cascade member (possibly as a side effect?). 

In this improvement `FormEntryActivity` calls `checkFastExternalCascadeInFieldList`, also in `SelectOneWidgetUtils` and also (as of this revision) calling `doCascadeCheck`; of which the side-effect in a field list is that hidden questions are reset when _unhidden_.

## Testing
_Unchanged as of this revision_

The issue appears resolved as outlined above when changes are tested manually against the issue form (when [slightly modified ](https://github.com/getodk/collect/files/6768015/Entrevista_Nacimientos_Etnicos_filtro%2B.zip) with no cascade splitting between groups).

For formal testing there are numerous potential use cases, representing combinations of:
- 2 types of itemset: internal (as a baseline and to validate the testing code) and fast external
- 4 appearances: plain, minimal, minimal autocomplete and just autocomplete (not used in practice?)
- 5 contexts: top-level; simple and nested groups; simple and nested field lists (nested not used in practice?)

### Test form
The [form](https://github.com/getodk/collect/files/6854731/selectOneReset.zip) derives from _[selectOneExternal.zip]( https://github.com/getodk/collect/files/5630004/selectOneExternal.zip)_ from #4258 - thanks @mmarciniak90. It covers
- four cascade members - seems the maximum in practice
- interpolated fields - actually relevance selects before last members as in the issue form
- use cases broken up into
  - sections covering each combination of itemset and appearance 
  - each section split into blocks covering the contexts 

The workbook includes these supporting sheets:

- The _variants_ sheet defines section numbers in terms of the two itemset types and the two essentially different appearances.
- The _asserts_ sheet records results of testing both before and after the update.
- The _master_ sheet defines five functionally identical context blocks:
  - _A_ - top level
  - _B_ - simple group
  - _C_ - nested group
  - _D_ - field list
  - _E_ - nested field list
- It includes two alternative **type** and four **appearance** columns, and prefills **defaults** ready for testing of reset behaviour.
- These are propagated in the _survey_ sheet into sections testing the various combinations of appearances and itemsets.
- For this draft PR the form implements just the four core variants:
  - 0 and 1 - internal itemsets with plain and minimal appearances
  - 2 and 3 - fast external itemsets

### Test class
`SelectOneResetTest` borrows extensively from `FieldListUpdateTest`. In each block it makes changes and asserts expected outcomes as set out in the workbook _asserts_ sheet. 

- The `SectionVariant` `enum` combines an `itemset` based on the **type** of its section with an `appearance` from the **appearance**.  

- The `Block` `enum` provides the appropriate strings for each `SectionVariant`.

The single test method iterates through the variants, thus visiting all sections of the prefilled form and running logically equivalent tests on the context blocks comprising each section. 

Tests are identified in the code as detailed in the workbook _asserts_ sheet. 

The code makes use of new convenience methods in
`FormEntryPage` that wrap useful formulations found in `FieldListUpdateTest`. 

`SelectOneResetTest` can be validated by running against the current codebase and checking that it fails where expected. Its progress can be monitored by filtering the log on 'SelectOne' which also picks up the traces from `SelectOneWidgetUtils`.  
