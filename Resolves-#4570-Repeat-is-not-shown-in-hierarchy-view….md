>     1. Remove the `SCENARIO_4570` debug code 
Done in 'Removed debug code'
>     2. Use the simpler form (posted in the issue) for the test rather than the veg form
Done in 'Updated test with simpler form'. Also checked that the test fails appropriately when in `FormHierarchyActivity` at L609ff the code is tweaked to
```
boolean asOldCode = true;
if (isEmpty && asOldCode ||
        // For #4570
        (!isFirst || forPicker)) {
    break;
}
```


