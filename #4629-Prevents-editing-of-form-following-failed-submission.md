Revives #4629

This revived PR includes updates based on comments from @lognaturel.

#### 1.  Removed all the 'before' bits and simplified code to match
- Done as _Simplified code by removing switch between update states_
- I'd forgotten how much of the complication was due to the switching 
#### 2.  Restored methods of `CursorLoaderFactory` to their original order
- Done as _Reverted/improved method order_
- I put them at the top for speed of access, forgot to put them back where I found them
- Also reordered the first two to match the remainder

Clearly a remaining to-do is the filter cursor method, which I can't see any way to test. 

If it's not used in current code, maybe action is not immediately necessary, 
and could  be delegated to a separate issue?