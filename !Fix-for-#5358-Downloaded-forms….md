# Update Form Download after Success dialog is cancelled

Fixes #5358 as reinterpreted here.


#### What has been done to verify that this works as intended?

Tested manually including simulation of failed download, 
and by adjustment of `FormsDownloadResultDialogTest`.

#### Why is this the best possible solution? Were any other approaches considered?
In effect this approach forces the updated expected behaviour 
>The user should be returned to the Main Menu (as they are when tapping OK).

in that the only available action is to press OK and be returned to the Main Menu.

A model for this was the Ready to Send screen, which behaves similarly (though visually in a less user-friendly way). 

#### How does this change affect users? Describe intentional changes to behavior and behavior that could have accidentally been affected by code changes. In other words, what are the regression risks?
Behaviour is now effectively as proposed.

#### Do we need any specific form for testing your changes? If so, please attach one.
No.

#### Does this change require updates to documentation? If so, please file an issue [here](https://github.com/getodk/docs/issues/new) and include the link below.
No.

-------
I can't help feeling this approach clashes with the usual semantics* of tapping outside a dialog:

- Responsive (A) - clears the dialog and redisplays the underlying screen.
- Unresponsive (B) - the dialog is blocking and requires interaction. 

An example of A is the current Download Form screen, where the screen is redisplayed without being updated.

B is what  happens in the Ready to Send screen (though A might be more appropriate since clearing the blocking dialog redisplays the underlying screen). 

We definitely don't want A, so B seems the natural alternative for Download Form. 

On the other hand the suggested response of clearing the dialog but not redisplaying the underlying screen, jumping instead to the main menu, arguably contravenes the principle of least surprise. 

Forgive me for splurging a bit on this, but I have given it quite a lot of thought. 

*I'm not sure semantics is the right word, but I can't think of a better one.

----------------------------------

I have two different doubts about the proposed approach, each reinforcing the other.

Firstly and specifically,

>A model for this was the Ready to Send screen…

On the principle of least surprise, shouldn't these two analogous screens share the same detail behaviour? 

1. Dialog appears. 
1. Tap outside, nothing happens.
1. Try tapping the OK button.
1. Aha!

Secondly and more generally, doesn't tapping outside a dialog typically cancel it so that you're returned to the underlying screen rather than a preceding one? (Which of course is the clearly undesirable behaviour of Download Form as it stands.)

- Incidentally, has anyone at ODK or in the wider mobile device world managed to define a coherent set of guidelines for dialog _behaviour_ (as opposed to visual layout)?
---------
(I'm assuming we're not updating Ready to Send on the lines you suggest for Download Form.)


> It's also helpful in review to have a short summary of what the PR intends to do.

Indeed, now updated above to show my workings in more detail. 


-----------
Addresses #5358

#### What has been done to verify that this works as intended?

Tested manually including simulation of failed download, 
and by adjustment of `FormsDownloadResultDialogTest`.

#### Why is this the best possible solution? Were any other approaches considered?
In effect this approach forces the updated expected behaviour 
>The user should be returned to the Main Menu (as they are when tapping OK).

in that the only available action is to press OK and be returned to the Main Menu.

A model for this was the Ready to Send screen, which behaves similarly (though visually in a less user-friendly way). 

#### How does this change affect users? Describe intentional changes to behavior and behavior that could have accidentally been affected by code changes. In other words, what are the regression risks?
Behaviour is now effectively as proposed.

#### Do we need any specific form for testing your changes? If so, please attach one.
No.

#### Does this change require updates to documentation? If so, please file an issue [here](https://github.com/getodk/docs/issues/new) and include the link below.
No.

#### Before submitting this PR, please make sure you have:
- [x] run `./gradlew checkAll` and confirmed all checks still pass OR confirm CircleCI build passes and run `./gradlew connectedDebugAndroidTest` locally.
- [x] verified that any code or assets from external sources are properly credited in comments and/or in the [about file](https://github.com/getodk/collect/blob/master/collect_app/src/main/assets/open_source_licenses.html).
- [x] verified that any new UI elements use theme colors. [UI Components Style guidelines](https://github.com/getodk/collect/blob/master/docs/CODE-GUIDELINES.md#ui-components-style-guidelines)
