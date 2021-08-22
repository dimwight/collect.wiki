https://github.com/getodk/collect/issues/3027

ODKView.setFocus{
>  FormController formController = Collect.getInstance().getFormController();
>         formController.jumpToIndex(index);
>         if (formController.indexIsInFieldList()) {
>             //Record the index whose question will want focus
>             formController.setFieldlistFocusIndex(index);
>             try {
>                 formController.stepToPreviousScreenEvent();
>             } catch (JavaRosaException e) {
>                 Timber.d(e);
>                 createErrorDialog(e.getCause().getMessage());
>                 return;
>             }
>         }
>         setResult(RESULT_OK);
>         finish();
>     }
 FormHierarchyActivity.onQuestionClicked{
>         FormController formController = Collect.getInstance().getFormController();
>         formController.jumpToIndex(index);
>         if (formController.indexIsInFieldList()) {
>             //Record the index whose question will want focus
>             formController.setFieldlistFocusIndex(index);
>             try {
>                 formController.stepToPreviousScreenEvent();
>             } catch (JavaRosaException e) {
>                 Timber.d(e);
>                 createErrorDialog(e.getCause().getMessage());
>                 return;
>             }
>         }
>         setResult(RESULT_OK);
>         finish();
>     }

FormEntryActivity.createView