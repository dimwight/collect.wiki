# Design notes - update

## The issue
No change from the previous analysis

## The update

_**Preparatory changes**_ are unaffected

#### _2_  Basic improvement
`SelectOneWidgetUtils` still has `checkFastExternalCascade`, still called from `clearFollowingItemsetWidgets`. Largely reverted to the original logic, with the addition of skipping interpolations. 

As previously, 
- Detects fast external cascade members from their query strings
- Skips over interpolated questions - including unrelated selects as in the issue form
- Returns at non-question - assumes cascades aren't split between groups/repeats

In the update,
- As in `clearFollowingItemsetWidgets`, resets any succeeding FEI question such as any about to be hidden	
- Because it therefore doesn't know when to stop, effectively sets a (not unreasonable) limit of one cascade per group. 
  - Trade off is completely correct behaviour
####  Field lists 
`checkFastExternalCascadeInFieldList` can't follow the logic of `checkFastExternalCascade` because the way questions from different cascades share the same view. Its iteration through the view questions quits if it encounters a query name not matching the latest found.
#### 'Unhide' reset 
For field lists, code previously in `updateFieldListQuestions` in `FormEntryActivity` has a close relative `resetUnhidden` called as needed from `checkFastExternalCascadeInFieldList`; thus minimising any regression risk. 
## Testing
### Test form
The [form workbook](https://github.com/getodk/collect/files/6767992/selectOneReset+.zip) has small but significant changes in the _asserts_ sheet
- Reflects the further improved behaviour of the update
- Assert codes fully specified
- Still just implements the four core variants:
  - 0 and 1 - internal itemsets with plain and minimal appearances
  - 2 and 3 - fast external itemsets
### Test class
`SelectOneResetTest` is now less of a work in progress, covering all tests specified in the workbook.

----
As delicately suggested by @lognaturel, here goes...

Resolves #4500 (I hope)

#### What has been done to verify that this works as intended?
Tested with new `SelectOneResetTest`.

#### Why is this the best possible solution? Were any other approaches considered?
See design notes below.

#### How does this change affect users? Describe intentional changes to behavior and behavior that could have accidentally been affected by code changes. In other words, what are the regression risks?
Improvement to behaviour from user perspective. 
No obvious regression risks. 

#### Do we need any specific form for testing your changes? If so, please attach one.

_[selectOneReset.zip](https://github.com/getodk/collect/files/6767992/selectOneReset.zip)_

#### Does this change require updates to documentation? If so, please file an issue [here]( https://github.com/getodk/docs/issues/new) and include the link below.
No documentation changes (behaviour now as expected)

#### Before submitting this PR, please make sure you have:
- [x ] run `./gradlew checkAll` and confirmed all checks still pass OR confirm CircleCI build passes and run `./gradlew connectedDebugAndroidTest` locally.
- [x ] verified that any code or assets from external sources are properly credited in comments and/or in the [about file](https://github.com/getodk/collect/blob/master/collect_app/src/main/assets/open_source_licenses.html).
- [x ] verified that any new UI elements use theme colors. [UI Components Style guidelines](https://github.com/getodk/collect/blob/master/CONTRIBUTING.md#ui-components-style-guidelines)

-----