# The resolution

This was coded (and can be tested) in discrete stages. 

## _Stage 1_ - A preparatory fix
`clearFollowingItemsetWidgets()` in `SelectOneWidget`
 sort of resets succeeding cascade members, but there’s no equivalent for `SelectOneMinimalWidget`. 
So to start with I recycled `clearFollowingItemsetWidgets()` by

-  moving it up to `ItemsWidget`

-  calling it from `SelectOneMinimalWidget` by analogy with `SelectOneWidget`

## _Stage 2_ - Initial improvement
`SelectOneWidgetUtils` now has 'checkFastExternalCascade()`, called it (for now) from `clearFollowingItemsetWidgets()`
- Detects fast external cascade members from their query strings
- Skips over interpolated questions - including unrelated selects as in the issue form
- Returns at non-question - assumes cascades aren't split between groups/repeats	
-----
A lot of stuff here, but both [the issue](https://github.com/getodk/collect/issues/4500) and my proposed resolution have turned out to be quite complex.

# The issue
On the basis that the issue is completely specified in [the form](https://github.com/getodk/collect/files/6246387/Entrevista_Nacimientos_Etnicos_filtro.xlsx) attached by @aurdipas, it has several distinct aspects.

- Most obviously, that members of cascades using fast external itemsets  should reset when preceding members are updated, as do those with internal itemsets. 

- This behaviour is most glaringly absent with minimal appearances - simple selects reset anyway when they can’t match an existing value in their current choices.

Desirable if less obvious behaviours also implied by the form are that

- Members should reset even when unrelated fields are interpolated in the cascade.

- Members hidden when non-relevant should be reset when made visible.

And all this should work inside groups and especially field lists.

The current behaviour may not only confuse the user, it permits saving of incoherent data.





