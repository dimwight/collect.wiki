## Debugging JavaRosa


JavaRosa is the form engine that powers Collect. If you want to debug or change that code while running Collect you can deploy it locally with Maven (you'll need `mvn` and `sed` installed):


1. Build and install your changes of JavaRosa (into your local Maven repo):

```bash
./gradlew publishToMavenLocal
```

2. Make the appropriate changes to these lines in `gradle/libs.versions.toml` (explained [here](https://developer.android.com/build/migrate-to-catalogs)):

```javarosa = { group = "org.getodk", name = "javarosa", version = "5.0.0" } # Online```

```# javarosa = { group = "org.getodk", name = "javarosa", version = "local" } # Local```




