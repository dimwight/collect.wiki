Revives #4629 for #4589

Includes updates based on comments from @lognaturel.

####  Removed all the 'before' bits and simplified code to match
- Done as _Simplified code by removing switch between update states_
- I'd forgotten how much of the complication was due to the switching 
####  Restored methods of `CursorLoaderFactory` to their original order
- Done as _Reverted/improved method order_
- I put them at the top for ease of access, forgot to put them back where I found them
- Also reordered the first two to match the remainder

A remaining to-do is the filter cursor method, which I can't see any way to test. If it's not used in current code, maybe action is not immediately necessary - could  be delegated to a separate issue?