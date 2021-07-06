# Test logic
The test class defines nine distinct but logically related assertions, encoded as 
(?ABC(e|h))|(DE)(1|2|3) where
- 123 is the general test number (would come first if syntax permitted)
- ABC tests a sequence of widgets
- DE tests widgets in a field list
## The form perspective
A curious feature of the tests is that they're executed in reverse order of how obvious each is. Here they are discussed in a more natural way.

The essential logic of each test is identical across sections of the form and the blocks within each section.
### Test 3: All reset on _state_ change
- When _state_ is changed, are all cascade members reset, including after an interpolated field (here _show-ward_)?
  - The most obviously critical test
  - Confirms that a cascade can be reset following a change in its (non-itemset) first member
### Test 2: _Ward_ reset on _city_ change
- When _city_ is changed, is _ward_ as remaining cascade member reset, despite following _show-ward_?
  - Less obvious but just as critical
  - Confirms that remaining cascade members can be reset following a change in a preceding (itemset) member
### Test 1: Ward reset on relevance 
- If _show-ward_ is set to hide _ward_ and _city_ changed, is _ward_ reset when unhidden?
  - The subtlest of the tests
  - If a preceding member is changed while a question is hidden, when it reappears any existing answer is almost certainly invalid
## The block perspective
Each block tests the update in a different context, the principal distinction being between
- **(A)BC** assertions - applied to stand-alone widget sequences and their corresponding hierarchy views 
- **DE** assertions - applied to widgets in field lists 

### (A)BC assertions
- Test widget states using conventional (form)**_e_**(ntry) assertions 
- Where practical, apply corresponding **_h_**(ierarchy) assertions for each test
- Not practical for the hierarchy views of the top-level **A** groups
### DE assertions
- Test widget states largely by navigating between widgets
- Don't need to test the hierarchy view since all resets are immediately visible.