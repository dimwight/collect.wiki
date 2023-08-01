Closes #5358?

#### What has been done to verify that this works as intended?

Tested manually including simulation of failed download. (In any case not possible to test formally for cancel attempt?)

#### Why is this the best possible solution? Were any other approaches considered?
In effect forces the expected behaviour. 

#### How does this change affect users? Describe intentional changes to behavior and behavior that could have accidentally been affected by code changes. In other words, what are the regression risks?
Behaviour is now effectively as proposed. No effect on test results.

#### Do we need any specific form for testing your changes? If so, please attach one.
No.

#### Does this change require updates to documentation? If so, please file an issue [here](https://github.com/getodk/docs/issues/new) and include the link below.
No.