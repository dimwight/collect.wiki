The validations of _time1_ and _time2_ both pass through `evaluateConstraint` in `FormDef`, arriving at `eval` in `XPathCmpExpr`, which compares the `double` results of two `XPathFuncExpr`s.  

However they take surprisingly different routes to these results, as follows.

#### Constraint `. <= now()`


#### Constraint `decimal-date-time(.) <= decimal-date-time(now())`





