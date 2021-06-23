Looks like Collect can't start unless its folder structure is already present. 

1. Check out a branch and make sure it's up to date - eg to _Merge pull request #4624_.  
2. Cold-boot the emulator, close and restart to refresh DFE.  
3. Open DFE, synchronise and delete _sdcard/Android/data/org.odk.collect.android_. 
4. Make Project, run Collect. 
5. 'Launch succeeded' but nothing happens and process dies - repetitions result in some combination of a black screen and 'ODK Collect keeps stopping'. 
5. Return to DFE and synchronise, deepest path is _/sdcard/Android/data/org.odk.collect.android/files/projects_. 
6. Run any Android test eg `:collect_app:connectedDebugAndroidTest`, stop it by closing and cold-booting the emulator (is there any other way?). 
7. Shut down and restart the emulator to refresh the DFE, all expected folders have appeared. 
8. Collect will now run!

