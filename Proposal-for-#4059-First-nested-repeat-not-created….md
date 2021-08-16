Proposal for resolving #4059 

This is very much a draft PR, if only because it's on the wrong repository.
I tried forking Javarosa but can't build it due to Checkstyle complaining about Windows line endings. 

So as a workaround I've cloned to Collect the classes that seem to need attention, then committed my proposed changes on top of them. 
This approach has at least the merit of being testable within Collect more or less as described in #4059. 

## The issue
Logging the state of the form instance shows that the crucial code is indeed in Javarosa. The initial instance tree is created with its nested repeat(s), but subsequent repeats are not. 

Stepping through creation of a repeat shows that in the template tree acquired in `FormDef.createNewRepeat`, the root has the right descendants.
However when called via `FormInstance.copyNode`, `TreeElement.deepCopy` fails to copy these because their multiplicity is `INDEX_TEMPLATE` ie -2; even if it did they would not subsequently be indexable. 

## The fix
The obvious solution is to clone the template tree and set multiplicities to `DEFAULT_MULTIPLICITY` ie 0: this will be correct for all nested repeats and the appropriate value for the repeat root is set in `copyNode`.

Both `copyNode` and `deepCopy` have multiple call sites, so modifying either will most likely (certainly?) result in regression.

However in `createNewRepeat`, we can pass to `copyNode` a clone of the template with adjusted multiplicities, created using an analogue in `TreeElement` of `deepCopy`. (The subsequent copying in `copyNode` will then be harmlessly redundant.)

This small change has the desired effect and should be safe from regression.

## The code
As noted above
- the first commit is of clones of the two Javarosa classes - incidentally generating some tens of PMD complaints 
- the second is of the proposed changes
- the third is of the test class and form

## Testing
`NestedRepeatTest` loads the form specified in `NestedRepeats.xlsx`, incidentally demonstrating that the fix works for at least one further level of nesting.
