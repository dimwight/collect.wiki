In `RangeDecimalWidget`, `setUpActualValueLabel` now checks the slider `stepSize` and if less than 1 applies `BigDecimal`.`setScale` to `actualValue`; parameter `newScale` is set to 3 to allow a one-eighth step ie 0.125.

In `RangeDecimalWidgetTest`, new  
`changingSliderValueToAnIntermediate_setsTheValueCorrectly`, is modelled on `changingSliderValueToAnyOtherThanTheMinOne_setsTheValueCorrectly`. By calling new `clickOnFractionalValue` in `SliderExt` it sets a value that traps the issue.

