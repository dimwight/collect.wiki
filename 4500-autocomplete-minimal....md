# Basic fix + improvement
##### 1.  Adapt `SelectOneWidget.clearFollowingItemsetWidgets`. 

##### 2.  Move it up to `ItemsWidget`

##### 3.  Call from `SelectOneMinimalWidget` by analogy with `SelectOneWidget`

##### 4.  Improve as `SelectOneWidgetUtils.checkFastExternalCascade` 
- called (for now) from `clearFollowingItemsetWidgets`
- Detects cascade members from their query strings
- Skips over interpolated questions - including unrelated selects as in the issue form
- Returns at non-question - assumes cascades aren't split between groups/repeats	
----
https://github.com/getodk/collect/issues/4500
https://github.com/getodk/collect/files/6246387/Entrevista_Nacimientos_Etnicos_filtro.xlsx

- A lot of stuff here, but both the issue and my proposed resolution have turned out to be quite complex.

# The issue
On the basis that the issue is completely specified in the form attached by @aurdipas, it has several distinct aspects.

- Most obviously, that members of cascades using fast external itemsets  should reset when preceding members are updated, as do those with internal itemsets. 

- This behaviour is most glaringly absent with minimal appearances - plain widgets can be forced to reset when they can’t match an existing value in their latest choices.

Desirable if less obvious behaviours also implied by the form are that

- Members should reset even when unrelated fields are interpolated in the cascade.

- Members hidden when non-relevant should be reset when made visible.

And all this should work inside groups and especially field lists.

The current behaviour may not only confuse the user, it could allow saving of incoherent data.

`SelectOneWidget.clearFollowingItemsetWidgets` attempts to reset succeeding cascade members, but there’s no equivalent for `SelectOneMinimalWidget`. 

Field lists as well
Basic fix aborts silently when cascade is in a field list as in issue form
updateFieldListQuestions resets only the next cascade member, possibly as a side effect. 
Variant as SelectOneWidgetUtils.checkFastExternalCascadeInFieldList, called from updateFieldListQuestions
Analogous code generates same behaviour
Final refinement - half a cherry on top
Resets relevant members when displayed:field lists - in updateFieldListQuestionsstandard - may be logically impossible, seems to happen anyway
Test forms
The issue appears resolved as outlined above when changes are tested manually against Entrevista_Nacimientos_Etnicos_filtro+.xlsx (slightly modified with no cascade splitting between groups)
Form checkFastExternalCascade.xlsx is derived from selectOneExternal.xlsx from #4258 - thanks mmarciniak90
The form includesfour cascade levels - seems the maximum in practiceinterpolated fields before fourth levels - actually relevance selects as in the issue form
The master sheet defines four essentially identical data blocks	○ A - top level	○ B - simple group	○ C - field list 	○ D - nested field listincludes two alternative type and four appearance columns prefills defaults ready for testing of reset behaviour.
The survey sheet propagates these into eight sections - combinations ofthe four appearances 	○ only three used in practice but included for completeness?internal itemsets to confirm baseline behaviour fast external itemsets as addressed in this PR
Test class
CheckFastExternalCascadeTest borrows extensively from ExternalSelectsTest and FieldListUpdateTest.
Tests for correct behaviour of each of the possible form variants:Reset of cascade members after edit of first and third Reset of relevant when enabled (?external field lists only)
Makes changes and asserts outcomes  in each block hide fourth member, change third, show fourthchange third memberchange first member
Demonstrates skipping interpolated questions 
The SectionVariant type definesan itemset style as defined in the form type an appearance as defined in the form appearance 
The single test method visits all sections of the prefilled form by iterating through the variantsrunning test code parameterized to the section for each variant
https://developer.android.com/training/testing/espresso/setup#set-up-environment


