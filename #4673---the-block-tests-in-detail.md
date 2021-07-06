## Overview
A strange feature of the tests is that they're executed in reverse order of how obvious each is: here they are discussed in a more natural way.
### Test 3: All reset on _state_ change
- When _state_ is changed, are all cascade members reset, including after an interpolated field (here _show-ward_)?
  - The most obvious one
  - Tests that a cascade can be checked from its non-itemset first member
### Test 2: _Ward_ reset on _city_ change
- When _city_ is changed, is _ward_ as remaining cascade member reset, despite following _show-ward_?
### Test 1: Ward reset on relevance 
- If _show-ward_ is set to hide _ward_ and _city_ changed, is _ward_ reset when unhidden?


