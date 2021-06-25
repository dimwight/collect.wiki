# Testing
The issue appears resolved as outlined above when changes are tested manually against 
the issue form (when 
[slightly modified ](Entrevista_Nacimientos_Etnicos_filtro+.xlsx) with no cascade splitting between groups).

For formal testing there are a large number of use cases to be tested, representing combinations of:
- 2 types of itemset: internal (as a baseline) and fast external
- 4 appearances: plain, minimal, minimal autocomplete and just autocomplete (never used in practice?)
- 4 contexts: top-level, simple group, top-level and nested field lists

The total of 32 is at least doubled if allowance is to be made for testing against the resolution stages. 
## The test form
Form _[checkFastExternalCascade.xlsx](checkFastExternalCascade.xlsx)_ is derived from selectOneExternal.xlsx from _#4258_ - thanks **@mmarciniak90**. It covers
- four cascade levels - seems the maximum in practice
- interpolated fields before fourth levels - actually relevance selects as in the issue form
- al the use cases listed above, arranged in a highly pragmatic order

The Excel workbook includes several support sheets.

- The _variants_ sheet defines section numbers in terms of the two itemset types and the two essentially different appearances.
- The _asserts_ sheet records the expected results of testing before and after the update.
- The _master_ sheet defines four functionally identical data blocks:
  - A - top level
  - B - simple group
  - C - field list
  - D - nested field list
- It includes two alternative **type** and four **appearance** columns, and prefills **defaults** ready for testing of reset behaviour.
These are propagated in the _survey_ sheet into eight sections covering all combinations of appearances and itemsets. 



Test class
CheckFastExternalCascadeTest borrows extensively from ExternalSelectsTest and FieldListUpdateTest.
Tests for correct behaviour of each of the possible form variants:Reset of cascade members after edit of first and third Reset of relevant when enabled (?external field lists only)
Makes changes and asserts outcomes  in each block hide fourth member, change third, show fourthchange third memberchange first member
Demonstrates skipping interpolated questions 
The SectionVariant type definesan itemset style as defined in the form type an appearance as defined in the form appearance 
The single test method visits all sections of the prefilled form by iterating through the variantsrunning test code parameterized to the section for each variant
https://developer.android.com/training/testing/espresso/setup#set-up-environment

# The update

This was coded - and can be tested - in discrete stages. 

## _Stage 1_ - Preparatory fix
`clearFollowingItemsetWidgets()` in `SelectOneWidget`
 sort of resets succeeding cascade members, but there’s no equivalent for `SelectOneMinimalWidget`. 

So to start with I recycled `clearFollowingItemsetWidgets()`:

-  Moved it up to `ItemsWidget`
-  Called it from `SelectOneMinimalWidget` by analogy with `SelectOneWidget`

## _Stage 2_ - Initial improvement
`SelectOneWidgetUtils` now has `checkFastExternalCascade()`, called (for now) from `clearFollowingItemsetWidgets()`
- Detects fast external cascade members from their query strings
- Skips over interpolated questions - including unrelated selects as in the issue form
- Returns at non-question - assumes cascades aren't split between groups/repeats	

# _Stage 3_ - Field lists as well
The basic fix aborts silently when the cascade is in a field list as in the issue form.
In `FormEntryActivity`, `updateFieldListQuestions` currently resets only the next cascade member (possibly as a side effect?). 

In this stage it calls `checkFastExternalCascadeInFieldList`, also living in `SelectOneWidgetUtils` as the functionality is identical - even though the code is actually simpler. 

# _Stage 4_ - A final refinement - half a cherry on top
For field lists, a small tweak to `updateFieldListQuestions` itself resets any cascade member controlled by **relevant** when it first appears. 

For standard views, it seems both to be logically impossible and to happen anyway - it's a mystery. 

-----
A lot of stuff here, but both [the issue](https://github.com/getodk/collect/issues/4500) and my proposed resolution have turned out to be quite complex.

# The issue
On the basis that the issue is completely specified in [the form](https://github.com/getodk/collect/files/6246387/Entrevista_Nacimientos_Etnicos_filtro.xlsx) attached by @aurdipas, it has several distinct aspects.

- Most obviously, that members of cascades using fast external itemsets  should reset when preceding members are updated, as do those with internal itemsets. 

- This behaviour is most glaringly absent with minimal appearances - simple selects reset anyway when they can’t match an existing value in their current choices.

Desirable if less obvious behaviours also implied by the form are that

- Members should reset even when unrelated fields are interpolated in the cascade.

- Members hidden when non-relevant should be reset when made visible.

And all this should work inside groups and especially field lists.

The current behaviour may not only confuse the user, it permits saving of incoherent data.

