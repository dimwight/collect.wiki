Took an initial look at this, partly as a way of getting to grips with repeats. 

The misbehaviour starts in `FormHierarchyActivity.refreshView` on entry to the switch case `EVENT_REPEAT`, where `FormController.isGroupRelevant` returns `false`. 

Hardly a Javarosa issue as an empty repeat is indeed not relevant, and simple to fix by checking for zero multiplicity. 

However now there's something to click, clicking gives problematic results with the pesky empty repeat. 

The current design assumes that the first repeat can never be empty, as will in most form designs be the case. However this is not so when as here the repeats derive from a multiple selection. The challenge is to ensure logical appearance when the first repeat is empty. 

A particular decision is needed for the corner case where all repeats are empty - if they are to be shown at all in the preceding view, what should happen when they're clicked?

What I've done is to make a click in such circumstances 'fall through' directly to the selection page, mimicking the result of clicking a relevant repeat.

Addressing the other cases of the empty first repeat required
- mastering the existing logic for the easy cases of the non-empty _Beans_ repeat.
- tracing how the current code gets diverted by the empty repeat
- ensuring that it gets back on track

 
