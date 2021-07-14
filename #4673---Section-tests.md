Anyone who feels this PR is scantily documented will welcome the explanation now added above of the cryptic test IDs in `SelectOneResetTest`.
## Section tests
For each variant section of the [test form](https://github.com/getodk/collect/files/6767992/selectOneReset.zip), `SelectOneResetTest` performs ten distinct but logically related tests. 

Each test is flagged in the code by an ID in a `//` comment and traced in the log. 

Expected results of the tests are given in the _asserts_ support sheet of the source form.
### Encoding of test IDs
IDs are encoded as _**((AA?)?BC)|(DE))(1|2|3|4)(e|h)?**_ where
- _**1|2|3|4**_ is a logical test number 
  - would come first if C syntax permitted (during development the IDs were `enums`)
- _**(AA?)?BC**_ tests a sequence of widgets in the (form)**_e_**(ntry) or **_h_**(ierarchy) views 
  - ie in blocks A to C of each section
- _**DE**_ tests the behaviour of widgets in a field list
  - in blocks D and E
### Test numbers
The purport of each test is defined by its number.

A quirk of the tests is that to simplify coding they're mostly executed in reverse order of how obvious they are, so here described in their natural order. 
#### _**3**_ - All reset on _state_ change
- When _state_ is changed, are all cascade members reset, including after an interpolated field (here _show-ward_)?
  - Confirms that a complete cascade will be reset following change in its (non-itemset) first member
  - The most obvious check
#### _**2**_ - _Ward_ reset on _city_ change
- When _city_ is changed, is _ward_ as remaining cascade member reset, despite following _show-ward_?
  - Confirms that remaining cascade members will be reset following change in a preceding (itemset) member
  - Less obvious than _**3**_ but just as critical
#### _**1**_ - _Ward_ reset on unhide (relevance changed)
- If _show-ward_ is set to hide _ward_ and then _city_ changed, is _ward_ reset when unhidden?
  - If a preceding member is changed while a question is hidden, then when the question is unhidden any existing answer will almost certainly be invalid
  - The subtlest of the tests but addresses what looks like a frequently-occurring issue
#### _**4**_ - Quit at new cascade
- An important feature of the new algorithm
### Block codes
Each block tests a different  widget context, the principal distinction being between
- **A?BC** - applied to widget sequences and their corresponding hierarchy views 
- **DE** - applied to widgets in field lists 

#### _**(AA?)?BC**_ assertions
- Test widget sequences using conventional (form)**_e_**(ntry) assertions 
- Where practical, apply corresponding **_h_**(ierarchy) assertions.
- Not practical for the hierarchy views of the top-level **_A_** groups.
- _**AA**_ test only in block A
#### _DE_ assertions
- Nothing is gained by testing both views as each displays all results.
- _**DE(1|2)e**_ test by navigating the expected states of widgets in the field list.
- _**DE(3|4)h**_ use the hierarchy view for ease of coding.