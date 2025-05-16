Thanks for alerting me to the root cause of the issue being the `BigDecimal` created in `RangeWidgetUtils` by `getActualValue`, which is currently called from both `RangeDecimalWidget` and `RangeIntegerWidget`.


Since the code of these classes is more or less identical, it can be pushed up into superclass `RangeBaseWidget` with a constructor parameter to switch the detail differences. 

This enables `getActualValue` just to pass through the float received from the slider, and `setUpActualValueLabel` can then be adjusted to suit.

-----------


Fixes #6424

#### Why is this the best possible solution? Were any other approaches considered?
Code improvement seems to fix issue; see _Design detail_ below. 

#### How does this change affect users? Describe intentional changes to behavior and behavior that could have accidentally been affected by code changes. In other words, what are the regression risks?
Issue behaviour has disappeared; passes new and all existing tests. 

#### Do we need any specific form for testing your changes? If so, please attach one.
[6424.xml.txt](?) demonstrates issue and fix.  

#### Does this change require updates to documentation? If so, please file an issue [here]( https://github.com/getodk/docs/issues/new) and include the link below.
No.

#### Before submitting this PR, please make sure you have:
- [x] added or modified tests for any new or changed behavior
- [x] run `./gradlew connectedAndroidTest` (or `./gradlew testLab`) and confirmed all checks still pass
- [x] added a comment above any new strings describing it for translators
- [x] added any new strings with date formatting to `DateFormatsTest`
- [x] verified that any code or assets from external sources are properly credited in comments and/or in the [about file](https://github.com/getodk/collect/blob/master/collect_app/src/main/assets/open_source_licenses.html).
- [x] verified that any new UI elements use theme colors. [UI Components Style guidelines](https://github.com/getodk/collect/blob/master/docs/CODE-GUIDELINES.md#ui-components-style-guidelines)

## Design detail
In `RangeDecimalWidget`, `setUpActualValueLabel` checks the slider `stepSize` and if less than 1 applies `BigDecimal`.`setScale` to `actualValue`; parameter `newScale` is set to 3 to allow a one-eighth step ie 0.125.

In `RangeDecimalWidgetTest`, `setup` enables trapping the issue by setting `getRangeStep` to return 0.1, which doesn't affect any of the existing tests. 

New `changingSliderValueToAnIntermediate_setsTheValueCorrectly` is modelled on `changingSliderValueToAnyOtherThanTheMinOne_setsTheValueCorrectly`. By calling new `clickOnFractionalValue` in `SliderExt` it sets a value that traps the issue.
