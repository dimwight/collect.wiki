Resolves #637

#### What has been done to verify that this works as intended?
Form defined by [datetime637.xlsx](
https://docs.google.com/spreadsheets/d/1UrnR79ny524vHpSSXnIxlAfI3EVs8djT
) reproduces the issue and verifies the fixes.

#### Why is this the best possible solution? Were any other approaches considered?
Fixes are self-evident?

#### How does this change affect users? Describe intentional changes to behavior and behavior that could have accidentally been affected by code changes. In other words, what are the regression risks?
Corrects previous misbehaviour; no regression risk?

#### Do we need any specific form for testing your changes? If so, please attach one.
As above.

#### Does this change require updates to documentation? If so, please file an issue [here]( https://github.com/getodk/docs/issues/new) and include the link below.
No?

----

### The issue
Tracing the state of the form instance as repeats are added shows that the key code is in JR. The initial instance is created with nested repeat(s), but subsequent repeats are empty to start with. 

Stepping through adding a repeat shows that in `FormDef` the template tree acquired in `createNewRepeat` has the appropriate members. However when this is passed to `FormInstance.copyNode`, `TreeElement.deepCopy` fails to include them because their multiplicities are all `INDEX_TEMPLATE` ie -2. Even if it did copy them, their multiplicities would stop them being indexable. 

### The fix
The obvious solution is to copy the whole template and set multiplicities to `DEFAULT_MULTIPLICITY` ie 0. This will be correct for all nested repeats and the appropriate value for the repeat root is set in `copyNode`.

Both `copyNode` and `deepCopy` have multiple call sites, so modifying either will most likely result in regression.

However in `createNewRepeat` we can pass to `copyNode` a clone of the template with adjusted multiplicities, created using an analogue in `TreeElement` of `deepCopy`. (The subsequent copying in `copyNode` will then be harmlessly redundant.)

This small change has the desired effect and should be safe from regression


## The fixes
For both constraints and rendering as detailed above the fix is simply to call the obviously correct method of `DateUtils`. 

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





