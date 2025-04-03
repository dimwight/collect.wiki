## Design detail

In `RangeDecimalWidgetTest`, `setup` enables trapping the issue by setting `getRangeStep` to return 0.1, which doesn't affect any of the existing tests. 

New `changingSliderValueToAnIntermediate_setsTheValueCorrectly` is modelled on `changingSliderValueToAnyOtherThanTheMinOne_setsTheValueCorrectly`. By calling new `clickOnFractionalValue` in `SliderExt` it sets a value that traps the issue.

In `RangeDecimalWidget`, `setUpActualValueLabel` checks the slider `stepSize` and if less than 1 applies `BigDecimal`.`setScale` to `actualValue`; parameter `newScale` is set to 3 to allow a one-eighth step ie 0.125.