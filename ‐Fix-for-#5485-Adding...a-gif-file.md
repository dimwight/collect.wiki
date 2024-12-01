Resolves #5485?

#### What has been done to verify that this works as intended?

Tested manually and with new `whenAnswerImageIsGif_hideImageViewAndShowErrorMessage` in `ImageWidgetTest`.

#### Why is this the best possible solution? Were any other approaches considered?

This more or less implements @seadowg's proposal
> We should make it so that they aren't able to select `.gifs`.

Doesn't seem possible to set MIME code to disallow `.gifs`, so in `BaseImageWidget` I reset `binaryName` to abort loading the image. 

Of course this entails the restriction applying to all usages of `ImageWidget`, do we mind?

#### How does this change affect users? Describe intentional changes to behavior and behavior that could have accidentally been affected by code changes. In other words, what are the regression risks?
Behaviour is now as proposed. Doesn't break any tests.

#### Do we need any specific form for testing your changes? If so, please attach one.
No, maybe images as in [Flowers.zip]() for manual verification. 

#### Does this change require updates to documentation? If so, please file an issue [here](https://github.com/getodk/docs/issues/new) and include the link below.
The new error message is enough?

#### Before submitting this PR, please make sure you have:
* [x]  run `./gradlew checkAll` and confirmed all checks still pass OR confirm CircleCI build passes and run `./gradlew connectedDebugAndroidTest` locally.
* [x]  verified that any code or assets from external sources are properly credited in comments and/or in the [about file](https://github.com/getodk/collect/blob/master/collect_app/src/main/assets/open_source_licenses.html).
* [x]  verified that any new UI elements use theme colors. [UI Components Style guidelines](https://github.com/getodk/collect/blob/master/docs/CODE-GUIDELINES.md#ui-components-style-guidelines)
