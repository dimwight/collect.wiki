1. Check out a branch and make sure it's up to date - eg to _Merge pull request #4624_.  
2. Cold-boot the emulator. 
3. Open DFE, synchronise and delete _sdcard/Android/data/org.odk.collect.android_. 
4. Make project, run Collect
5. 'Launch succeeded' but nothing happens and process dies - repetitions result in some combination of a black screen and 'ODK Collect keeps stopping'
5. Return to DFE, deepest path is _/sdcard/Android/data/org.odk.collect.android/files/projects_
6. Run eg :collect_app:connectedDebugAndroidTest, stop it by cold-booting the emulator (is there any other way?). 
7. Cycle the emulator to refresh the DFE, all expected folders have appeared. 
8. Collect will now run!