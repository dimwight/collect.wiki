Thought an expert such as yourself might be interested/amused by yet another AS problem I've encountered but fortunately resolved. 

Couldn't understand the stated cause, even less the solution.

1. I accepted the upgrade to the latest Kotlin plugin 1.5.21 in the vain hope it would stop some spurious editor warnings. 
1. I was then unable to run any Collect unit tests, with errors such as:
`collect [testDebug]:w: Runtime JAR files in the classpath should have the same version.`
1. So I took the hint and updated build.gradle to
`ext.kotlin_version='1.5.21'`
1. This at least generated the same error everywhere:
`collect_app:compileDebugUnitTestKotlin e: error while writing C:\Users\dimwi\collect\collect_app\build\tmp\kotlin-classes\debugUnitTest\org\odk\collect\android\projects\ProjectListItemViewTest$shows Google account and "Google Drive" if protocol is Google Drive$generalSettings.class (Permission denied)`
1. I checked the folder path, it existed and was writable within Windows.
1. Just to gather some more data, I tracked down the test class complained of and deleted it. 
1. Problem solved!
1. Reinstating the class reliably recreates the problem.

Any ideas about what was happening?
