The validations of _time1_ and _time2_ both pass through `evaluateConstraint` in `FormDef`, arriving at `eval` in `XPathCmpExpr`. This compares the `double` results of two `XPathFuncExpr`s - `a` for `.` and `b` for `now()`.  

However they take surprisingly different routes to these results, as follows.

#### Constraint `. <= now()`
Starts by evaluating `a` as an `XPathNodeset` and `b` as a `Date` using 
`new DateTime().toDate()` at L337. Then passes both to `toNumeric` 

#### Constraint `decimal-date-time(.) <= decimal-date-time(now())`





