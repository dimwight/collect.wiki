https://github.com/getodk/collect/issues/4795

Thanks **@lognaturel** for these encouraging words and for clarifying the underlying issue. In the example from **@grzesiek2010** the XLS tries to use `select_one_external` which of course calls up a fast external itemset. 

Perhaps a user tripping up over this fairly subtle issue might indeed be glad of an informative dialog ('toast'?), particularly for an otherwise undocumented feature. I'd be happy to have a go at this - could someone can point me at a suitable model to follow?
