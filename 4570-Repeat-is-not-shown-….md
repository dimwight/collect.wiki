Took an initial look at this, partly as a way of getting to grips with repeats. 

The misbehaviour starts in `FormHierarchyActivity.refreshView` on entry to the switch case `EVENT_REPEAT`, where `FormController.isGroupRelevant` returns `false`. 

Hardly a Javarosa issue as an empty repeat is indeed not relevant, and simple to fix by checking for zero multiplicity. 

However now there's something to click, clicking gives problematic results with the pesky empty repeat. 

