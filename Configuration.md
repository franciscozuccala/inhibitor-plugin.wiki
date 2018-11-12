- If you want to configure the maven local repository in every build, add the following line to your build.gradle
  ```gradle
  ext.CONFIGURE_LOCAL_MAVEN_REPOSITORY = true
  ```
  this allows to get the local maven repository configuration without having to execute explicitly the configureLocalMavenRepository task 

- If you want to execute the start of nexus in every build, add the following line to your build.gradle
  ```gradle
  ext.ENABLE_START_NEXUS = true
  ```
  this allows starting the nexus without having to execute explicitly the configureNexus and startNexus tasks

- If you want to start Nexus before all dependencies of the project are resolved, follow the next steps:
  - Create a folder in your root project (At the same level of the build.gradle) called buildSrc
  - Inside create a build.gradle file.

  [[docs/images/buildSrc-example.png]]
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
  - or: 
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

  ext. CONFIGURE_LOCAL_MAVEN_REPOSITORY = true

  configureLocalMavenRepository{
      nexusRepository = "https://github.com/franciscozuccala/nexus.git"
      def gitUser = project.hasProperty('GIT_USER') ? project.ext.get('GIT_USER') : System.getenv('GIT_USER')
      def gitToken = project.hasProperty('GIT_TOKEN') ? project.ext.get('GIT_TOKEN') : System.getenv('GIT_TOKEN')
      authenticated gitUser, gitToken  
   }

  saveNexus{
      nexusRepository = "https://github.com/franciscozuccala/nexus.git"
      authenticated "franciscozuccala", "mypassword"
      nexusBranch = "master"
  }
  ```