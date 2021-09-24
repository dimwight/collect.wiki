And to explicitly answer your other questions as well.

> ...I couldn't see why selecting 'beans' would result in different behaviour from selecting other vegetables. 

_Beans_ is special because it's the first item in the _veg_type_ choices; if checked, the first repeat is non-empty/relevant, otherwise empty/non-relevant. And it's the first repeat that generates the Frequencies item: only if non-empty under the existing logic (hence the issue), with my fix always.

Finally

>Is there maybe a simpler/smaller form that could illustrate the problem?

I think this this is the minimal form to demonstrate the issue.
