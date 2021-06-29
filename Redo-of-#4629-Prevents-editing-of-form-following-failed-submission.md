Revives #4629 for #4589

Includes updates based on comments from @lognaturel.

####  Removed all the 'before' bits and simplified code to match
- Done as _Simplified code by removing switch between update states_
- I'd forgotten how much of the complication was due to the switching 
####  Restored methods of `CursorLoaderFactory` to their original order
- Done as _Reverted/improved method order_
- I put them at the top for ease of access, forgot to put them back where I found them
- Also reordered the first two to match the remainder



# Design notes - updated

### `CursorLoaderFactory`
`createSavedInstancesCursorLoader()` adds `STATUS_SUBMISSION_FAILED` to the filter along with `STATUS_SUBMITTED`.

A remaining to-do is the filter cursor method, which I can't see any way to test. If it's not used in current code, maybe action is not immediately necessary - could  be delegated to a separate issue?
	
### `FormResubmissionTest`
Closely derived from `SendFinalizedFormTest`. Simulates a connection drop-out
with flag `noHttpPostResult` causing a series of calls to `Thread.sleep()`

* Called from the override of `uploadSubmissionAndFiles()` in the anonymous `StubOpenRosaServer` passed to the `TestDependencies` in the `RuleChain`.
This approach necessitated constructors for `TestDependencies` that set the final `StubOpenRosaServer` member.
****
#### Before submitting this PR, please make sure you have:
- [x ] run `./gradlew checkAll` and confirmed all checks still pass OR confirm CircleCI build passes and run `./gradlew connectedDebugAndroidTest` locally.
- [x ] verified that any code or assets from external sources are properly credited in comments and/or in the [about file](https://github.com/getodk/collect/blob/master/collect_app/src/main/assets/open_source_licenses.html).
- [x ] verified that any new UI elements use theme colors. [UI Components Style guidelines](https://github.com/getodk/collect/blob/master/CONTRIBUTING.md#ui-components-style-guidelines)