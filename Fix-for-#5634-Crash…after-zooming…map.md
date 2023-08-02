Minimal fix for #5634

#### What has been done to verify that this works as intended?

Tested manually.

#### Why is this the best possible solution? Were any other approaches considered?
Avoids crash in `GoogleMapFragment.zoomToBoundingBox` by handling `IllegalStateException` thrown by `CameraUpdateFactory`, borrowing `catch` code from 

#### How does this change affect users? Describe intentional changes to behavior and behavior that could have accidentally been affected by code changes. In other words, what are the regression risks?
Behaviour is now effectively as proposed. No effect on test results.

#### Do we need any specific form for testing your changes? If so, please attach one.
No.

#### Does this change require updates to documentation? If so, please file an issue [here](https://github.com/getodk/docs/issues/new) and include the link below.
No.