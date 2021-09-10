Turns out your suggestions were helpful in that they put me on the right track, however the actual anwer came out different. 

On looking `autocrlf` up in the Git book I found at https://git-scm.com/docs/git-config the following: 

> _core.autocrlf_...Setting this variable to "true" is the same as setting the text attribute to "auto" on all files and core.eol to "crlf"... 
to have CRLF line endings in your working directory... 
can be set to _input_, in which case no output conversion is performed.

So this makes no promises about working files which are what Checkstyle was failing on. 

But then on the same page is the following:
>_core.eol_...
Sets the line ending type to use in the working directory for files that are marked as text... 
ignored if core.autocrlf is set to true or input

This seemed much more promising and indeed does the trick.

So now I was ready to close this PR with thanks for your assistance, except that as a next stage I wanted to test my updated Javarosa code in Collect as described above. 

Unfortunately following [these instructions](https://github.com/getodk/collect#debugging-javarosa)
brings me up against another problem, well described [here]
(https://stackoverflow.com/questions/63227624/import-source-code-module-in-android-studio-is-not-working). 
In the absence of any error message it does seem likely that I need to prepare my Javarosa folder somehow before trying to import it?

Any thoughts?



----------------------------------------------------------------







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
