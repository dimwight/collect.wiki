Addresses Collect #4059

#### What has been done to verify that this works as intended?
Verified in Collect as described in (closed) #4797. Tests `FormNavigationTestCase` and `TriggerableDagTest` have been updated to match the improvement.

#### Why is this the best possible solution? Were any other approaches considered?
Offers a straightforward resolution of the issue raised, there's no evident fix in Collect.

#### How does this change affect users? Describe intentional changes to behavior and behavior that could have accidentally been affected by code changes. In other words, what are the regression risks?
Now behaves as a user would naturally expect; code changes have been deliberately isolated (see below) to avoid regression risk.

#### Do we need any specific form for testing your changes? If so, please attach one.

Defined in _[NestedRepeats.xlsx](https://github.com/getodk/collect/files/7000892/NestedRepeats.xlsx)_ (derived from @seadowg form in #4059)

#### Does this change require updates to documentation? If so, please file an issue [here]( https://github.com/getodk/docs/issues/new) and include the link below.
No update needed?
### The issue
Tracing the state of the form instance as repeats are added shows that the key code is in JR. The initial instance is created with nested repeat(s), but subsequent repeats are empty to start with. 

Stepping through adding a repeat shows that in `FormDef` the template tree acquired in `createNewRepeat` has the appropriate descendants. However when this is passed to `FormInstance.copyNode`, `TreeElement.deepCopy` fails to include them because their multiplicities are all `INDEX_TEMPLATE` ie -2. Even if it did copy them, their multiplicities would stop them being indexable. 

### The fix
The obvious solution is to clone the template tree and set multiplicities to `DEFAULT_MULTIPLICITY` ie 0: this will be correct for all nested repeats and the appropriate value for the repeat root is set in `copyNode`.

Both `copyNode` and `deepCopy` have multiple call sites, so modifying either will most likely result in regression.

However in `createNewRepeat` we can pass to `copyNode` a clone of the template with adjusted multiplicities, created using an analogue in `TreeElement` of `deepCopy`. (The subsequent copying in `copyNode` will then be harmlessly redundant.)

This small change has the desired effect and should be safe from regression.

#
Hi @seadowg, you'll be interested to know I finally worked out my own solution to this, which works quite elegantly in the latest AS. Can document this if anyone is interested. 

Since #4059 was yours originally, do take a look at the revised version of this PR now on JR as #?
