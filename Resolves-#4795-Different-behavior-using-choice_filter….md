https://github.com/getodk/collect/issues/4795

From a quick look the key point seems that in `ItemsetDao`, `getSelectionStringAndPopulateArguments` silently ignores any `queryString` not containing _=_.

