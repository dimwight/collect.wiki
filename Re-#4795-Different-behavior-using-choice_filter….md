https://github.com/getodk/collect/issues/4795

From a quick look the key point seems to be that in `ItemsetDao`, `getSelectionStringAndPopulateArguments` expects any`queryString` to contain '=', as do those in _selectOneExternal.xml_ for instance.

Missing the '=', it silently ignores the query so no filter is applied. 

I don't have the expertise to fill such a gap, unless we think it's worth adding a Timber message flagging it. 

