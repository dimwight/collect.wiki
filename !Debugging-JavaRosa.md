## Debugging JavaRosa


JavaRosa is the form engine that powers Collect. If you want to debug or change that code while running Collect you can deploy it locally with Maven (you'll need `mvn` and `sed` installed):


1. Build and install your changes of JavaRosa (into your local Maven repo):

```bash
./gradlew publishToMavenLocal
```

2. Make the appropriate changes to these lines in `gradle/libs.versions.toml`

```javarosa = { group = "org.getodk", name = "javarosa", version = "5.0.0" } # Online```

```# javarosa = { group = "org.getodk", name = "javarosa", version = "local" } # Local```


1. Change `const val javarosa = javarosa_online` in `Dependencies.kt` to `const val javarosa = javarosa_local`

