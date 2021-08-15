https://github.com/getodk/collect/issues/4059

{person{age child{name}} person{age child{name}}}}

{person{age child{name}} person{age child{name} child{name}}}}

{person{age child{name}} person{age child{name} child{name}} person{age}}}


## Testing
`NestedRepeatTest` loads the form specified in _NestedRepeats.xlsx_