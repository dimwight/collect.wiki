I've been exploring further how JR handles dates, partly stimulated by the work that resulted in #652. However without even delving into the code it looks like some sense can be made of the underlying logic. 

It's easier to look in the hierarchy view to see what's going on. So in the form defined by _date-calcs-651.xlsx_ you can see clearly which calculations evaluate to numbers and which to dates.
- _calc_0_ and _calc_1_ show that a path to data `/data/d`  and a reference `${d}` evaluate equally to a date - which makes sense since no actual calculation is being performed.
- _calc_2_, _calc_3_ and indeed _calc_4_ show that a substantive calculation evaluates to a number rather than a date; and _calc_5_ that of course the number can be passed to a further calculation.
- _calc_6_ shows that an arbitrary number can be converted to a date

Since this all perfectly logical and enables arbitrary calculations on dates, is there any pressing need for an improvement to the code? 

-----
You could just insert the `date()` function:
```
<bind calculate="date( /data/d  + 1)" nodeset="/data/calc-date-inline" readonly="true()" type="date" />
```