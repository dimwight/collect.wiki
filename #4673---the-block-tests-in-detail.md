## Overview
A strange feature of the tests is that they're executed in reverse order of how obvious each is: here they are discussed in a more natural way.
### Test 3: All reset on _state_ change
When the _state_ answer is changed, are all cascade members reset, including after an interpolated field (here the _show-ward_ switch)?
### Test 2: _Ward_ reset on _city_ change
When the _city_ answer is changed, is the _ward_ as remaining cascade member reset, despite following the _show-ward_ switch?
### Test 1: Ward reset on relevance 
If the _show-ward_ switch is set to hide the _ward_ and the _city_ changed, when the _ward_ is unhidden has it been reset?


