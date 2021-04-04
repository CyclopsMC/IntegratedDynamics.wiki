This page gives basic instructions for developers on how to get started with writing an addon for Integrated Dynamics.

# 1. Add dependency

As a first step, include Integrated Dynamics as a dependency into your `build.gradle` file:

```gradle
repositories {
    maven {
        name "Cyclops Repo"
        url "https://oss.jfrog.org/artifactory/simple/libs-release/"
    }
}

dependencies {
    compile fg.deobf("org.cyclops.integrateddynamics:IntegratedDynamics:${integrateddynamics_version}")
}
```

# 2. Determine a version

The `${integrateddynamics_version}` is a variable that can refer to a `gradle.properties` file.
If this file does not exist yet, create it in the same directory as your `build.gradle` file, which can look as follows:

```
integrateddynamics_version=1.16.5-1.7.1-61
```

In order to select a version to depend on, you can select one of our [maven repo](https://oss.jfrog.org/artifactory/simple/libs-release/org/cyclops/integrateddynamics/IntegratedDynamics/)