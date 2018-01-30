# Configuration
If you want to start Nexus before all dependencies of the project are resolved follow the next steps:
- Create a folder in your root project (At the same level of the build.gradle) called buildSrc
- Inside create a build.gradle file.
- On it configure the inhibitor-plugin. An example of this is:
```gradle
buildscript {
    repositories {
        maven { url 'https://jitpack.io' }
    }
    dependencies {
        classpath 'com.github.franciscozuccala:inhibitor-plugin:1.0.2'
    }
}

apply plugin: 'inhibitor'

ext.ENABLE_START_NEXUS = true

configureNexus{
    nexusRepository = "https://github.com/franciscozuccala/nexus.git"
    authenticated "franciscozuccala", "mypassword" // In case of being a private repository or need write access
    nexusBranch = "master" 
}

saveNexus{
    nexusRepository = "https://github.com/franciscozuccala/nexus.git"
    authenticated "franciscozuccala", "mypassword"
    nexusBranch = "master"
}

```