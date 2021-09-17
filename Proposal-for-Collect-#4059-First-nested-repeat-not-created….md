Hi @seadowg, you'll be interested to know I eventually worked out an almost bizarre solution that nonetheless works quite elegantly in the latest AS. Can document this if anyone is interested. 

Since #4059 was yours originally, do take a look at the revised version of this PR now on JR as #?

#
Addresses Collect #4059

#### What has been done to verify that this works as intended?
Verified in Collect as described in (closed) #4797. 

#### Why is this the best possible solution? Were any other approaches considered?
Seems a natural and effective fix for the issue raised: no evident fix in Collect.

#### How does this change affect users? Describe intentional changes to behavior and behavior that could have accidentally been affected by code changes. In other words, what are the regression risks?
Now behaves as a user would naturally expect; code changes have been deliberately isolated (see **Design notes** below) to avoid regression risk.

#### Do we need any specific form for testing your changes? If so, please attach one.

Defined in _?.xlsx_

#### Does this change require updates to documentation? If so, please file an issue [here]( https://github.com/getodk/docs/issues/new) and include the link below.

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
