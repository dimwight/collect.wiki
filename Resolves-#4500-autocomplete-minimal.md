# Design notes
A lot of stuff here, but both [the issue](https://github.com/getodk/collect/issues/4500) and my proposed resolution have turned out to be quite complex.

## The issue
Whatever the merits of this PR, definitely a shout out to **[@aurdipas](https://github.com/aurdipas)** for a [form](https://github.com/getodk/collect/files/6246387/Entrevista_Nacimientos_Etnicos_filtro.xlsx) that demonstrates so clearly the undesired behaviour of selects with fast external itemsets. 
- Most obviously, members of cascades using fast external itemsets often don't reset when preceding members are updated, in constrast to their behaviour with internal itemsets. 

- This behaviour is most glaringly apparent with minimal appearances - simple selects reset anyway when they can’t match an existing value in their current choices.

Desirable if less obvious behaviours also implied by the form are that

- Members should reset even when unrelated fields are interpolated in the cascade.

- Members hidden when non-relevant should be reset when made visible.

And all this should work inside groups and especially field lists.

Not only may the current behaviour confuse the user, it permits saving of incoherent data.

## The update

This was coded - and can be tested - in discrete stages. 

#### _Stage 1_ - Preparatory fix
`clearFollowingItemsetWidgets` in `SelectOneWidget`
 sort of resets succeeding cascade members, but there’s no equivalent in `SelectOneMinimalWidget`. 

So to start with I recycled `clearFollowingItemsetWidgets`:

-  Moved it up to `ItemsWidget`
-  Called it from `SelectOneMinimalWidget` by analogy with `SelectOneWidget`

Also `SelectOneWidgetUtils` gets a first version of inner `enum` `UpdateStage`.

#### _Stage 2_ - Initial improvement
`SelectOneWidgetUtils` now has `checkFastExternalCascade`, called (for now) from `clearFollowingItemsetWidgets`
- Detects fast external cascade members from their query strings
- Skips over interpolated questions - including unrelated selects as in the issue form
- Returns at non-question - assumes cascades aren't split between groups/repeats	

#### _Stage 3_ - Field lists as well
The basic fix aborts silently when the cascade is in a field list as in the issue form.
In `FormEntryActivity`, `updateFieldListQuestions` currently resets only the next cascade member (possibly as a side effect?). 

In this stage it calls `checkFastExternalCascadeInFieldList`, also living in `SelectOneWidgetUtils` as the functionality is identical - though the code is trickier. 

#### _Stage 4_ - A final refinement - half a cherry on top
For field lists, a small tweak to `updateFieldListQuestions` itself resets any cascade member controlled by **relevant** when added to the view. 

For standard views, it seems both to be logically impossible and to happen anyway - it's a mystery. 

I've made this a separate stage especially because it adapts existing code of some complexity. 
I don't see any danger of regression, but maybe the most recent maintainer can consider?

## Testing
The issue appears resolved as outlined above when changes are tested manually against 
the issue form (when 
[slightly modified ](Entrevista_Nacimientos_Etnicos_filtro+.xlsx) with no cascade splitting between groups).

For formal testing there are numerous use cases to be tested, representing combinations of:
- 2 types of itemset: internal (as a baseline) and fast external
- 4 appearances: plain, minimal, minimal autocomplete and just autocomplete (never used in practice?)
- 4 contexts: top-level, simple group, top-level and nested field lists

The total of 32 is at least doubled if allowance is to be made for testing against the resolution stages. 

### Test form
Form _[selectOneReset.xlsx](selectOneReset.xlsx)_ derives from 
_[selectOneExternal.zip]( https://github.com/getodk/collect/files/5630004/selectOneExternal.zip)_ from _#4258_ - thanks **@mmarciniak90**. It covers
- four cascade levels - seems the maximum in practice
- interpolated fields before fourth levels - actually relevance selects as in the issue form
- all the use cases, arranged in a highly pragmatic order

The workbook includes the following support sheets:

- The _variants_ sheet defines section numbers in terms of the two itemset types and the two essentially different appearances.
- The _asserts_ sheet records the expected results of testing before and after the update.
- The _master_ sheet defines four functionally identical data blocks:
  - A - top level
  - B - simple group
  - C - field list
  - D - nested field list
- It includes two alternative **type** and four **appearance** columns, and prefills **defaults** ready for testing of reset behaviour.
These are propagated in the _survey_ sheet into eight sections covering all combinations of appearances and itemsets. 

### Test class
`SelectOneResetTest` borrows extensively from `ExternalSelectsTest` and `FieldListUpdateTest`. In each block it makes changes and asserts expected outcomes as set out in the workbook _asserts_ sheet. 

- The `SectionVariant` `enum` defines an `itemset` based on the **type** of its section, and an `appearance` from the **appearance**.  

- The `Block` `enum` provides the appropriate strings for each `SectionVariant`.

The single test method visits all sections of the prefilled form, iterating through the variants and running test code parameterized to the section for each variant. Parameterisation is controlled according to the `UpdateStage` from `SelectOneWidgetUtils` under test. 

I've made so bold as to add convenience methods to 
`FormEntryPage` wrapping some useful formulations from `FieldListUpdateTest`. 