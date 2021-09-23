Hi @seadowg, I'm sorry you're finding this issue so hard to disentangle, it's trivial on the face of it but quite subtle. 

I hope you'll find my latest commit of some help. In essence it recapitulates my own investigations and proposed resolution, by adding to `FormHierarchyActivity` a temporary `enum Scenarios4570` and associated class constant `SCENARIO_4570`. 

The four members of `Scenarios4570` encapsulate the possible permutations of two flags. 
#### Flag `testWithBeans`
This is checked in `FormHierarchyTest` in the method now renamed to `showsRepeatsWhenFirstIsEmpty` (hitherto with the placeholder name 'empty_first_repeat'). It chooses which of two forms to open: _empty_first_repeat.xml_ which tests the issue as defined in #4570, or _empty_first_repeat_beans.xml_ (somehat confusingly named) which tests scenarios where there is a non-empty first repeat. The only difference between the two is at L10 between `<veg_type>2 3 5</veg_type>` and `<veg_type>1 2 3 5</veg_type>`. 

Based on the state of `testWithBeans` the test then adjusts its expectations of what `FormHierarchyTest` should display given the form chosen. 

Incidentally, I use the term 'empty' in preference to 'non-relevant' because it describes the repeat so precisely ie in XML `<veg_repeat/>` as opposed to 'non-empty' as below

```
    <veg_repeat>
        <veg_group>
            <veg_name>Beans</veg_name>
           <veg_often />
        </veg_group>
    </veg_repeat>
```

#### Flag `restoreOldCode`
This is checked in `FormHierarchyActivity` at L624, and when set negates the effect of my proposed fix. 

After this explanation I'm sure you'll realise that by setting the `values()` index for `SCENARIO_4570` you can quickly cycle through permutations of the two flags, with the following results:

0. `WITH_BEANS_OLD_CODE` will obviously pass as its first repeat will be non-empty
0. `WITHOUT_BEANS_OLD_CODE` won't pass because of its empty first repeat
0. `WITH_BEANS_NEW_CODE` will pass as before
0. `WITHOUT_BEANS_NEW_CODE` will also pass despite having an empty first repeat

You can of course observe all this happening by stepping through the relevant code. In `FormHierarchyActivity` you will note the importance of testing `shouldShowRepeatGroupPicker` to ensure that repeat items appear in a picker. 

Once again rather a long explanation, I hope it helps. 
