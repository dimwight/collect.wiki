Turns out your suggestions were helpful in that they put me on the right track, however the actual anwer came out different. 

On the principle of RTFM if all else fails, I searched the Git book for `autocrlf` and found at https://git-scm.com/docs/git-config the following: 
> core.autocrlf
>
>Setting this variable to "true" is the same as setting the text attribute to "auto" on all files and core.eol to "crlf". Set to true if you want to have CRLF line endings in your working directory and the repository has LF line endings. This variable can be set to _input_, in which case no _output conversion_ is performed.

However this makes no promises about working files which are what Checkstyle was failing on. 

But then on the same page is the following:
>core.eol
>
>Sets the _line ending type to use in the working directory_ for files that are marked as text (either by having the text attribute set, or by having text=auto and Git auto-detecting the contents as text). Alternatives are _lf_ ...this value is ignored if core.autocrlf is set to true or input

So I tried the following:

1. Ran `git config --list --show-origin` to find settings of `core.autocrlf`
1. Set them all to `false`
1. Ran `git config --global core.eol lf` 
1. Ran `git config --list --show-origin` again to confirm the change had taken
1. Deleted my _javarosa_ project and cloned it again. 
1. Ran `build` which now passes both Checkstyle tasks. 

So now I can close this PR with thanks for your assistance, having raised Javarosa #? based on 
your #4059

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
