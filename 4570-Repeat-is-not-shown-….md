Took an initial look at this, partly as a way of getting to grips with repeats. 

The trouble seems to start in `FormHierarchyActivity.refreshView` on entry to the switch case `EVENT_REPEAT`, where `FormController.isGroupRelevant` returns `false`. 

Hardly a Javarosa issue as an repeat is indeed not relevant, and simple to fix by checking for zero multiplicity. 


