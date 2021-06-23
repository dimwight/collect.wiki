- A lot of stuff here, but both the issue and my proposed resolution have turned out to be quite complex.

# The issue

On the basis that the issue is specified in the form attached by @auridepas, it has several distinct aspects.

- Most obviously, that members of cascades using fast external itemsets  should reset when preceding members are updated, as do those with internal itemsets. 

- This behaviour is most glaringly absent with minimal appearances - plain widgets can be forced to reset when they can’t match an existing value in their latest choices.

Less obviously desirable behaviours implied by the form are that

- Members should reset even when unrelated fields are interpolated in the cascade.

- Members hidden when non-relevant should be reset when made visible.

And all this should work inside groups and especially field lists.

The current behaviour may not only confuse the user, it could allow saving of incoherent data.

`SelectOneWidget.clearFollowingItemsetWidgets` attempts to reset succeeding cascade members, but there’s no equivalent for `SelectOneMinimalWidget`. 



