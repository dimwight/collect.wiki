And to explicitly answer your other questions as well:

> ...why selecting 'beans' would result in different behaviour from selecting other vegetables. 

_Beans_ is special because it's the _first_ item in the _veg_type_ choices; if it's not selected the first repeat is empty. And it's the first repeat that triggers the Frequencies repeat header in the hierarchy view: under the existing logic it doesn't if empty and therefore non-relevant (hence the issue), with my fix it always does.

Finally

>Is there maybe a simpler/smaller form that could illustrate the problem?

I do think this is the minimal form to demonstrate the issue.