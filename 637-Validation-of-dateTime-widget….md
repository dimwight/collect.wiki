Resolves #637

#### What has been done to verify that this works as intended?
Form defined by [datetime637.xlsx](
https://docs.google.com/spreadsheets/d/1UrnR79ny524vHpSSXnIxlAfI3EVs8djT
) reproduces the bugs and verifies the fixes.

- `datetime` _time1_ is constrained with `. <= now()`
- `datetime` _time2_ is constrained with `decimal-date-time(.) <= decimal-date-time(now())`
- `note` _note12_ renders the two answers 

#### Why is this the best possible solution? Were any other approaches considered?
Fixes are self-evident?

#### How does this change affect users? Describe intentional changes to behavior and behavior that could have accidentally been affected by code changes. In other words, what are the regression risks?
Corrects previous misbehaviour; no regression risk?

#### Do we need any specific form for testing your changes? If so, please attach one.
As above.

#### Does this change require updates to documentation? If so, please file an issue [here]( https://github.com/getodk/docs/issues/new) and include the link below.
No?

----





## The issue
Reproduced in [datetime637.xlsx]() which demonstrates the two points raised by @yanokwa. Curiously these are thematically related but completely independent in the code. 

### Effect of constraints

Questions _time1_ and _time2_ have different constraints. The validations of both pass through `evaluateConstraint` in `FormDef`, arriving at `eval` in `XPathCmpExpr`. This compares the `double` results of evaluating two `XPathExpression`s - `a` for `.` and `b` for `now()`.  

However _time1_ and _time2_ take surprisingly different routes to these results.

#### _time1_ - constrained with `. <= now()`
- `a` is an `XPathPathExpr`, `b` is an `XPathFuncExpr` with `name` of `"now"`.

To start with `a` evaluates to an `XPathNodeset`, and `b` to a `Date` using 
`new DateTime().toDate()`. These results are then passed to `toNumeric` in `XPathFuncExpr`, which converts the `a` result into a `Date` using `unpack` in `XPathNodeset`, then both results to `double` using `daysSinceEpoch` in `DateUtils`. 

This of course is wrong as it truncates the value to whole days, the call should be to `fractionalDaysSinceEpoch` which doesn't. 

#### _time2_ - constrained with `decimal-date-time(.) <= decimal-date-time(now())`
- Both `a` and `b` are `XPathFuncExpr`s with `name` of `"decimal-date-time"`.

Both `a` and `b` evaluate directly to `double` results by calling `toDecimalDateTime` with parameters created as for _time1_ - for `a` the unpacked value of _time2_, for `b` the `Date` value of `now()`. The results are not truncated, so the `XPathCmpExpr` evaluates correctly. 

### Rendering of date and time
The `note` _note12_ following questions _time1_ and _time2_ confirms that for `dateTime` answers only the date is currently rendered. The reason is very simple - in `XPathFuncExpr` a `Date` is currently formatted in `toString` by calling `formatDate` in `DateUtils` rather than `formatDateTime`. 

## The fixes
For both constraints and rendering as detailed above the fix is to call the obviously correct method of `DateUtils`. 




