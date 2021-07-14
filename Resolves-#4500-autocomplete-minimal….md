**NOTE** This documents a new and hopefully improved version of the PR as submitted below.

Resolves #4500

#### What has been done to verify that this works as intended?
Tested with new `SelectOneResetTest`.

#### Why is this the best possible solution? Were any other approaches considered?
See design notes below.

#### How does this change affect users? Describe intentional changes to behavior and behavior that could have accidentally been affected by code changes. In other words, what are the regression risks?
Improvement to behaviour from user perspective. 
No apparent regression risks. 

#### Do we need any specific form for testing your changes? If so, please attach one.

?_[selectOneReset.zip](https://github.com/getodk/collect/files/6767992/selectOneReset.zip)_

#### Does this change require updates to documentation? If so, please file an issue [here]( https://github.com/getodk/docs/issues/new) and include the link below.
No documentation changes (behaviour now as expected)

#### Before submitting this PR, please make sure you have:
- [x ] run `./gradlew checkAll` and confirmed all checks still pass OR confirm CircleCI build passes and run `./gradlew connectedDebugAndroidTest` locally.
- [x ] verified that any code or assets from external sources are properly credited in comments and/or in the [about file](https://github.com/getodk/collect/blob/master/collect_app/src/main/assets/open_source_licenses.html).
- [x ] verified that any new UI elements use theme colors. [UI Components Style guidelines](https://github.com/getodk/collect/blob/master/CONTRIBUTING.md#ui-components-style-guidelines)

-----
# Design notes
A lot of stuff here, but both [the issue](https://github.com/getodk/collect/issues/4500) and the proposed resolution have turned out to be quite complex. Z

## The issue
A shout out to @aurdipas for a [form](https://github.com/getodk/collect/files/6246387/Entrevista_Nacimientos_Etnicos_filtro.xlsx) that demonstrates clearly the undesired behaviour of selects with fast external itemsets. 
- Most obviously, members of cascades using fast external itemsets don't reset (or at best not immediately) when preceding members are updated, in constrast to their behaviour with internal itemsets. 

- This behaviour is most glaringly apparent with minimal appearances, especially in field lists - plain select widgets do reset when they can’t match an existing value in their current choices.

Desirable if less obvious behaviours also implied by the form are that

- Members should reset even when unrelated fields are interpolated in the cascade.
- Members hidden when non-relevant should be reset when made visible.

And all this should work inside groups and especially field lists; the hierarchy views should be reset immediately upon each change.

Not only may the current behaviour confuse the user, it permits saving of incoherent data.

So a resolution to this issue must focus on resetting the answers for a complete cascade, rather than just ensuring that widgets reset when rendered. 

## The update

#### Preparatory changes
`clearFollowingItemsetWidgets` in `SelectOneWidget`
 sort of resets succeding cascade members, but hitherto there’s been no equivalent in `SelectOneMinimalWidget`. 

So to start with I recycled `clearFollowingItemsetWidgets`:
-  Pulled it up to `ItemsWidget`
-  Called it from `SelectOneMinimalWidget` by analogy with `SelectOneWidget`

#### Widget sequences (one per view)
`SelectOneWidgetUtils` now has `checkFastExternalCascade`, called (for now) from `clearFollowingItemsetWidgets`, of which it develops the original algorithm. 
- Detects fast external cascade members from their query strings.
- Skips over interpolated questions - including unrelated selects as in the issue form.
- Returns at non-question or on encountering a new cascade.
- Like its predecessor, has the helpful side-effect that it resets answers that are about to be hidden	

#### _3_  Field lists improvement
The basic fix aborts silently when the cascade is in a field list as in the issue form.

In `FormEntryActivity`, `updateFieldListQuestions` currently resets only the next cascade member (possibly as a side effect?). 

In this improvement it calls `checkFastExternalCascadeInFieldList`, also living in `SelectOneWidgetUtils`. 

The algorithm used is identical, except that
- it iterates through answers not model indexes
- answers are reset when unhidden

#### _4_  Relevance reset (on unhide)
For field lists, a tweak to `updateFieldListQuestions` itself resets any cascade member controlled by **relevant** when it's added to the view.  

This adapts existing code of some complexity - I don't see any danger of regression, but maybe the most recent maintainer should consider?

For standard views, reset on relevance ought to be logically impossible but happens somehow in the widget view, though not in the hierarchy. More puzzling still, behaviour before the update was correct but isn't now. 

## Testing
The issue appears resolved as outlined above when changes are tested manually against the issue form (when [slightly modified ](https://github.com/getodk/collect/files/6768015/Entrevista_Nacimientos_Etnicos_filtro%2B.zip) with no cascade splitting between groups).

For formal testing there are numerous use cases, representing combinations of:
- 2 types of itemset: internal (as a baseline) and fast external
- 4 appearances: plain, minimal, minimal autocomplete and just autocomplete (never used in practice?)
- 5 contexts: top-level; simple and nested groups; simple and nested field lists

### Test form
The [form](https://github.com/getodk/collect/files/6767992/selectOneReset.zip) derives from _[selectOneExternal.zip]( https://github.com/getodk/collect/files/5630004/selectOneExternal.zip)_ from #4258 - thanks @mmarciniak90. It covers
- four cascade levels - seems the maximum in practice
- interpolated fields before fourth levels - actually relevance selects as in the issue form
- all the use cases, arranged in a pragmatic order

The workbook includes these supporting sheets:

- The _variants_ sheet defines section numbers in terms of the two itemset types and the two essentially different appearances.
- The _asserts_ sheet records results of manual testing both before and after the update.
- The _master_ sheet defines five functionally identical context blocks:
  - _A_ - top level
  - _B_ - simple group
  - _C_ - nested group
  - _D_ - field list
  - _E_ - nested field list
- It includes two alternative **type** and four **appearance** columns, and prefills **defaults** ready for testing of reset behaviour.
- These are propagated in the _survey_ sheet into sections testing the various combinations of appearances and itemsets.
- For this draft PR the form just implements the four core variants:
  - 0 and 1 - internal itemsets with plain and minimal appearances
  - 2 and 3 - fast external itemsets

### Test class
`SelectOneResetTest` borrows extensively from `FieldListUpdateTest`. In each block it makes changes and asserts expected outcomes as set out in the workbook _asserts_ sheet. 

- The `SectionVariant` `enum` combines an `itemset` based on the **type** of its section with an `appearance` from the **appearance**.  

- The `Block` `enum` provides the appropriate strings for each `SectionVariant`.

The single test method iterates through the variants, thus visiting all sections of the prefilled form, and runs test code parameterized to the section for each variant.  

The code makes use of new convenience methods in
`FormEntryPage` that wrap useful formulations found in `FieldListUpdateTest`. 

`SelectOneResetTest` can be validated by running against the current codebase and checking that it fails (mostly) where expected. 

It's currently somewhat of a work in progress. 