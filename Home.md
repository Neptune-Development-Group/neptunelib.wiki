Setup
```gradle
repositories {
    maven { url 'https://jitpack.io'
        metadataSources {
            artifact() //Look directly for artifact
        }
     }
}

dependencies {
   modImplementation "com.github.Neptune-Development-Group:neptunelib:${project.neptunelib_version}" // NeptuneLib is made by Creativious DM him on discord if you have a problem

   include "com.github.Neptune-Development-Group:neptunelib:${project.neptunelib_version}" // NeptuneLib is made by Creativious DM him on discord if you have a problem
}
```