Adapt SelectOneWidget.clearFollowingItemsetWidgets. 
Move it up to ItemsWidget
Call from SelectOneMinimalWidget by analogy with SelectOneWidget
Improve as SelectOneWidgetUtils.checkFastExternalCascade called from clearFollowingItemsetWidgetsDetects cascade members from their query stringsSkips over interpolated questions - including unrelated selects (issue form)Returns at non-question - assumes cascades aren't split between groups/repeats	
