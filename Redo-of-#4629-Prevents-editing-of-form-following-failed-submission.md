Revives #4629 for #4589

Includes improvements based on comments from @lognaturel.

# Design notes - updated

### `CursorLoaderFactory`
The single argument version of
`createSavedInstancesCursorLoader` adds `STATUS_SUBMISSION_FAILED` to the filter along with `STATUS_SUBMITTED`.

The two argument version has not been touched as it's not obvious how to test it - maybe leave for another time?

A remaining to-do is the filter cursor method, which I can't see any way to test. If it's not used in current code, maybe action is not immediately necessary - could  be delegated to a separate issue?
	
### `FormResubmissionTest`
Closely derived from `SendFinalizedFormTest`. Simulates a connection drop-out
with flag `noHttpPostResult` causing a series of calls to `Thread.sleep()`

* Called from the override of `uploadSubmissionAndFiles()` in the anonymous `StubOpenRosaServer` passed to the `TestDependencies` in the `RuleChain`.
This approach necessitated constructors for `TestDependencies` that set the final `StubOpenRosaServer` member.
--------
#### Before submitting this PR, please make sure you have:
- [x ] run `./gradlew checkAll` and confirmed all checks still pass OR confirm CircleCI build passes and run `./gradlew connectedDebugAndroidTest` locally.
- [x ] verified that any code or assets from external sources are properly credited in comments and/or in the [about file](https://github.com/getodk/collect/blob/master/collect_app/src/main/assets/open_source_licenses.html).
- [x ] verified that any new UI elements use theme colors. [UI Components Style guidelines](https://github.com/getodk/collect/blob/master/CONTRIBUTING.md#ui-components-style-guidelines)