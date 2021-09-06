>  a clean check out or only once you've added/changed code? 

To be exact, 
1. I followed instructions at
https://github.com/getodk/javarosa,
to fork and download project to Intellij.
2. I ran `gradle build`.
3. The build failed with these messages:

>Execution failed for task ':checkstyleJmh'.
>Checkstyle rule violations were found. See the report at: file:///...jmh.html

>Checkstyle files with violations: 18

>Checkstyle violations by severity: [error:1984]

All the errors were `Do not use Windows line endings`

To my eye the most appropriate solution would be to remove Checkstyle from the build, is this not possible?



Proposal for resolving #4059 

This is very much a draft PR since it's on the wrong repository.
I tried forking Javarosa but can't build it due to Checkstyle complaining about Windows line endings. 

As a workaround I cloned to Collect the classes that seem to need attention, then committed my proposed changes on top of them. 
This approach has at least the merit of being testable within Collect more or less as described in #4059. 

## The issue
Logging the state of the form instance shows that the crucial code is indeed in Javarosa. The initial instance tree is created with its nested repeat(s), but subsequent repeats are not. 

Stepping through creation of a repeat shows that in the template tree acquired in `FormDef.createNewRepeat` the root has the right descendants.
However when called via `FormInstance.copyNode`, `TreeElement.deepCopy` fails to copy these because their multiplicity is `INDEX_TEMPLATE` ie -2; even if it did copy them their multiplicities would stop them being indexable. 

## The fix
The obvious solution is to clone the template tree and set multiplicities to `DEFAULT_MULTIPLICITY` ie 0: this will be correct for all nested repeats and the appropriate value for the repeat root is set in `copyNode`.

Both `copyNode` and `deepCopy` have multiple call sites, so modifying either will most likely (certainly?) result in regression.

However in `createNewRepeat` we can pass to `copyNode` a clone of the template with adjusted multiplicities, created using an analogue in `TreeElement` of `deepCopy`. (The subsequent copying in `copyNode` will then be harmlessly redundant.)

This small change has the desired effect and should be safe from regression.

## The code
As noted above
- the first commit clones the two Javarosa classes - incidentally generating some tens of PMD complaints 
- the second makes the proposed changes
- the third comprises the test class and form

## Testing
`NestedRepeatTest` loads the form specified in
_[NestedRepeats.xlsx](https://github.com/getodk/collect/files/6998812/NestedRepeats.xlsx)_, incidentally demonstrating that the fix works for at least one further level of nesting.
