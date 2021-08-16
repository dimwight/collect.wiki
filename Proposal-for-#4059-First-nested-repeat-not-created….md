Proposal for resolving #4059 

This is very much a draft PR, if only because it's on the wrong repository.
I tried forking Javarosa but can't even build it as Checkstyle complains about Windows line endings. 

So as a workaround I've cloned to Collect the classes that seem to need attention, then committed my proposed changes. 
This approach has at least the merit of being testable within Collect on the same terms as those described in the issue. 

## The issue
Logging of the state of the form instance shows that the issue is indeed in Javarosa. The initial **Person** tree is created with its nested repeat(s), but subsequent **Person** repeats are not. 

Stepping through creation of a repeat shows that in the template tree acquired in `FormDef.createNewRepeat`, the root has the expected descendants.
However when called via `FormInstance.copyNode`, `TreeElement.deepCopy` fails to copy these descendants because their multiplicity is `INDEX_TEMPLATE` ie -2; even if it did they would not subsequently be indexable. 

## The fix
The obvious solution is to copy the complete template while setting multiplicities to `DEFAULT_MULTIPLICITY` ie 0: this will be correct for all nested repeats and the appropriate value for the root repeat is set at the end of `FormInstance.copyNode`.

Both `FormInstance.copyNode` and `TreeElement.deepCopy` have multiple call sites, so modifying either will most likely (certainly?) result in regression.

However in `FormDef.createNewRepeat`, we can pass to `FormInstance.copyNode` a copy of the template with multiplicities set, created using an analogue in `TreeElement` of `deepCopy`. (The subsequent copying in `FormInstance.copyNode` will then be redundant but harmless.)

This small change has the desired effect and should be safe from regression.

## The code
As noted above
- the first commit is of clones of Javarosa classes
- the second is of the proposed changes
- the third is of the test class and form

## Testing
`NestedRepeatTest` loads the form specified in `NestedRepeats.xlsx`, incidentally demonstrating that the fix works for at least one further level of nesting.
