I had a thought - switch to the instructions for building a jar and referencing it in Collect. I built my jar, but didn't succeed in setting the path.
1. To start with I deliberately broke the Collect build by opening _Dependencies.kt_ and changing the value of `javarosa` to the name of my new jar.
1. In _collect_app/build.gradle_, found the `dependencies` section.
1. Took a guess that I needed to update the `implementation(Dependencies.javarosa)` block. 
1. Pasted in the suggested code, deliberately not changing the dummy path and hoping for just a complaint about the bad path.
1. Instead got `Could not find method compile()`. [Apparently](https://stackoverflow.com/questions/20700053/how-to-add-local-jar-file-dependency-to-build-gradle-file/20700183#20700183) 
 "Gradle updates have deprecated `compile` ...in favor of `implementation` ..." which suggests the instructions are a bit dated.
1. Unfortunately the Gradle documentation is even more opaque than Git and doesn't even seem to be searchable.  

#
I'm raising this because I looked at Collect #4059 and it seems the solution is indeed on the Javarosa side. 

My proposed solution was described in now-closed Collect [#4797](https://github.com/getodk/collect/pull/4797) which I raised in the first instance because I couldn't build Javarosa in AS on Windows. This problem has now been resolved as described there, but I need some help before I can offer a new PR. 

The only way I know how to test my solution is from Collect as described in the closed PR. Can someone suggest a JR test that would be functionally equivalent?