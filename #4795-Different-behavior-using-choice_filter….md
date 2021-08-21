https://github.com/getodk/collect/issues/4795

From a quick look the key point seems that in 

ItemsetDao.getSelectionStringAndPopulateArguments

        if (queryString.indexOf('=') != -1) {
