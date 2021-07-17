Thought an expert such as yourself might be interested/amused by a yet another AS problem I've encountered but fortunately resolved. 

Couldn't understand the stated cause, but even less the solution.

1. I accepted the upgrade to the latest Kotlin plugin 1.5.21 because I hoped it would stop some spurious editor warnings. 
1. I was then unable to run any Collect unit tests, with errors such as:
collect [testDebug]:
w: Runtime JAR files in the classpath should have the same version. [These files were found in the classpath:[none!]
SelectOneWidgetTest, All in collect.collect_app:
e: org.jetbrains.kotlin.backend.common.BackendException: Backend Internal error: Exception during file facade code generation]
So I took the hint and updated build.gradle [ from
ext.kotlin_version='1.4.30']
to
ext.kotlin_version='1.5.21'
This at least generated the same error everywhere:
[collect [testDebug], SelectOneWidgetTest, All in collect.collect_app:]
: collect_app:compileDebugUnitTestKotlin
e: error while writing C:\Users\dimwi\collect\collect_app\build\tmp\kotlin-classes\debugUnitTest\org\odk\collect\android\projects\ProjectListItemViewTest$shows Google account and "Google Drive" if protocol is Google Drive$generalSettings$1$1.class (Permission denied)
I checked the folder path, it existed and was writable within Windows.
Just to gather some more data, I tracked down the test class complained of and deleted it. 
Problem solved!
Any ideas about what was happening?
