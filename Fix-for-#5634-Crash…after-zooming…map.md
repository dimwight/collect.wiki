Minimal fix for #5634

#### What has been done to verify that this works as intended?
Tested manually using issue form.

#### Why is this the best possible solution? Were any other approaches considered?
Avoids crash in `GoogleMapFragment.zoomToBoundingBox` by handling `IllegalStateException` thrown by `CameraUpdateFactory`, using `catch` code from #5393.

#### How does this change affect users? Describe intentional changes to behavior and behavior that could have accidentally been affected by code changes. In other words, what are the regression risks?
Behaviour is undesirable but no longer disastrous. 
?No effect on test results.

#### Do we need any specific form for testing your changes? If so, please attach one.
As provided in #5634.

#### Does this change require updates to documentation? If so, please file an issue [here](https://github.com/getodk/docs/issues/new) and include the link below.
No.