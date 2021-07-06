Anyone who feels this PR is scantily documented should be delighted at the following explanation of the assertion codes liberally employed throughout the code of `SelectOneResetTest`.

## The encoding
The `SelectOneResetTest` defines nine distinct but logically related assertions, encoded as _**(A?BC)|(DE)(1|2|3)(e|h)?**_ where
- _**1|2|3**_ is the general test number (would come first if syntax permitted)
- _**A?BC**_ tests a sequence of widgets in the (form)**_e_**(ntry) or **_h_**(ierarchy) views
- _**DE**_ tests widgets in a field list
## Test numbers
The purport of each assertion is defined by its test number.
- A curious feature of the tests is that they're executed in reverse order of how obvious each is. 
### 3 - All reset on _state_ change
- When _state_ is changed, are all cascade members reset, including after an interpolated field (here _show-ward_)?
  - The most obviously critical test
  - Confirms that a complete cascade can be reset following a change in its (non-itemset) first member
### 2 - _Ward_ reset on _city_ change
- When _city_ is changed, is _ward_ as remaining cascade member reset, despite following _show-ward_?
  - Less obvious but just as critical
  - Confirms that remaining cascade members can be reset following a change in a preceding (itemset) member
### 1 - _Ward_ reset on relevance 
- If _show-ward_ is set to hide _ward_ and then _city_ changed, is _ward_ reset when unhidden?
  - The subtlest of the tests
  - If a preceding member is changed while a question is hidden, when it reappears any existing answer is almost certainly invalid
## The block codes
Each block tests a different  widget context, the principal distinction being between
- **A?BC** - applied to stand-alone widget sequences and their corresponding hierarchy views 
- **DE** - applied to widgets in field lists 

### A?BC assertions
- Test widget states using conventional (form)**_e_**(ntry) assertions 
- Where practical, apply corresponding **_h_**(ierarchy) assertions 
- Not practical for the hierarchy views of the top-level **A** groups
### DE assertions
- Test widget states largely by navigating between widgets
- Don't need to test the hierarchy view since all resets are immediately visible.