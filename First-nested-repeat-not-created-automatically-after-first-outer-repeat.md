I had a thought - try the instructions for building a jar and referencing it in Collect. I built my jar, but didn't get on with setting the path in _build.gradle_ (presumably the one in _collect_app_ is meant?).
1. To start with, deliberately broke the build by opening _Dependencies.kt_ and changing the value of `javarosa`.
1. In _collect_app/build.gradle_, found the `dependencies` section.
1. Took a guess that I needed to update the `implementation(Dependencies.javarosa)` block. 
1. Pasted in the suggested code, deliberately not changing the dummy path:
>`compile files('/path/to/javarosa/build/libs/javarosa-x.y.z-SNAPSHOT.jar')`
1. Hoped for just a complaint about the bad path, but got instead 
>`Could not find method compile()`

#
I'm raising this because I looked at Collect #4059 and it seems the solution is indeed on the Javarosa side. 

My proposed solution was described in now-closed Collect [#4797](https://github.com/getodk/collect/pull/4797) which I raised in the first instance because I couldn't build Javarosa in AS on Windows. This problem has now been resolved as described there, but I need some help before I can offer a new PR. 

The only way I know how to test my solution is from Collect as described in the closed PR. Can someone suggest a JR test that would be functionally equivalent?