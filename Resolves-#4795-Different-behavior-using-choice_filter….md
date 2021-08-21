https://github.com/getodk/collect/issues/4795

From a quick look the key point seems to be that in `ItemsetDao`, `getSelectionStringAndPopulateArguments` silently ignores any `queryString` not containing '='.

I don't have the expertise to fill such a gap, unless we think it's worth adding a Timber message flagging up the gap. 

