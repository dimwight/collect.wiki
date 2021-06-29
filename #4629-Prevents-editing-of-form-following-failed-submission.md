My to-do list based on your comments

1. Remove all the before bits and simplify code to match
- Done as 'Simplified code by removing switch between update states'
- I'd forgotten how much of the complication was due to the switching 
1. Put methods of `CursorLoaderFactory` back in their original order
- I put them at the top for speed of access, forgot to put them back where I found them
- Then reordered the first two to match the remainder
1. Investigate testing of the filter cursor

- The last of these is tricky 
  - and not immediately necessary?
- Delegate to a separate issue?