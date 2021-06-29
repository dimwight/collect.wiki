Revives [#4629]( https://github.com/getodk/collect/pull/4629)
for #4589

#### What has been done to verify that this works as intended?
Tested with new `FormResubmissionTest`.

#### Why is this the best possible solution? Were any other approaches considered?
See **Design Notes** (updated) below.

#### How does this change affect users? Describe intentional changes to behavior and behavior that could have accidentally been affected by code changes. In other words, what are the regression risks?
Small change to behaviour from user perspective. 
No obvious regression risks. 

#### Do we need any specific form for testing your changes? If so, please attach one.
No form required. 

#### Does this change require updates to documentation? If so, please file an issue [here]( https://github.com/getodk/docs/issues/new) and include the link below.
https://github.com/getodk/docs/issues/1367
****
## Design Details
Please excuse this rather elaborate account; writing it did help me refine the code significantly. 
### `CursorLoaderFactory`
Just one tiny mod seems to do the job: `createSavedInstancesCursorLoader()` adds `STATUS_SUBMISSION_FAILED` to the filter along with `STATUS_SUBMITTED`.
* For demo and WIP purposes the change is switched with class variable `beforeUpdate`.
	
### `FormResubmissionTest`
Closely derived from `SendFinalizedFormTest`, with two flags setting the following server behaviours:  
* `noHttpPostResult` causes a series of calls to `Thread.sleep()` - simulating a connection drop-out.
* `rejectResubmission` sets a limit of a single call for submissions passing the same file - simulating the response to resubmission after unintended editing.

The pair of `whenFailedForm…Resubmission()` methods simulate/test 'before' and 'after' behaviours. Both methods
* initialise the appropriate value of `CursorLoaderFactory.beforeUpdate`
* depend on `handleFlag` detailed below first to set `STATUS_SUBMISSION_FAILED` and then to reject or accept resubmission.
* need manual intervention as I haven't been able to work out how to simulate clicking on a CANCEL dialog. 
* call the slightly tweaked `MainMenuPage.clickViewSentForm()`
* share preliminary code defined in `createAndSubmitFormWithFailure()`

`handleFlag()` defines server responses to the states of the above-mentioned flags. 
* Called from the override of `uploadSubmissionAndFiles()` in the anonymous `StubOpenRosaServer` passed to the `TestDependencies` in the `RuleChain`.
This approach necessitated constructors for `TestDependencies` that set the final `StubOpenRosaServer` member.
****
#### Before submitting this PR, please make sure you have:
- [x ] run `./gradlew checkAll` and confirmed all checks still pass OR confirm CircleCI build passes and run `./gradlew connectedDebugAndroidTest` locally.
- [x ] verified that any code or assets from external sources are properly credited in comments and/or in the [about file](https://github.com/getodk/collect/blob/master/collect_app/src/main/assets/open_source_licenses.html).
- [x ] verified that any new UI elements use theme colors. [UI Components Style guidelines](https://github.com/getodk/collect/blob/master/CONTRIBUTING.md#ui-components-style-guidelines)
Revives 
[#4629]( https://github.com/getodk/collect/pull/4629)
for #4589

Includes improvements based on comments from @lognaturel.

# Design notes - updated

#### `CursorLoaderFactory`
The single-argument version of
`createSavedInstancesCursorLoader` adds `STATUS_SUBMISSION_FAILED` to the filter along with `STATUS_SUBMITTED`.

The two-argument version remains unchanged as it's not obvious how to test it - maybe leave for another time?
	
#### `FormResubmissionTest`
Closely derived from `SendFinalizedFormTest`. Simulates a connection drop-out
with flag `noHttpPostResult` causing a series of calls to `Thread.sleep()`
in the override of `uploadSubmissionAndFiles()` of the anonymous `StubOpenRosaServer` passed to the `TestDependencies` in the `RuleChain`.

This approach necessitated constructors for `TestDependencies` that set the final `StubOpenRosaServer` member.
--------
#### Before submitting this PR, please make sure you have:
- [x ] run `./gradlew checkAll` and confirmed all checks still pass OR confirm CircleCI build passes and run `./gradlew connectedDebugAndroidTest` locally.
- [x ] verified that any code or assets from external sources are properly credited in comments and/or in the [about file](https://github.com/getodk/collect/blob/master/collect_app/src/main/assets/open_source_licenses.html).
- [x ] verified that any new UI elements use theme colors. [UI Components Style guidelines](https://github.com/getodk/collect/blob/master/CONTRIBUTING.md#ui-components-style-guidelines)