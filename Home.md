Welcome to the StarData wiki!
Here is where you can find usage guides and information in a little easier way than just JavaDocs and find the entry point into the library as well. JavaDocs are provided though, so feel free to browse them.  
## To use this Library
You must add JitPack as a repo, below is for Gradle  
```groovy
repositories {
    maven {
        url = 'https://www.jitpack.io'
    }
}
```  
Then to use this library as a dependency  
```goovy
dependencies {
    implementation 'com.github.StarDevelopmentLLC:StarData:{MODULE}:{VERSION}'
}
```  
Replace {MODULE} with your chosen MySQL Type or the api module to compile against it.  
Replace {VERSION} with the module version. Go here: https://www.jitpack.io/#StarDevelopmentLLC/StarData/ and click on "Get It" on the version you want, then you can select the "Subproject" to get a copy/paste link, doing this can also get you the Maven stuff for it.  
If you wish to use any of the utilities in StarLib, please ensure that you add that as a dependency as well. StarData shades and relocates what it needs from StarLib and is not available to dependent projects.  

For some reason, I can't get this library to properly use the shaded StarLib classes for internal use, so you must add StarLib as a dependency. The lastest version should work just fine.  

Continue to the tutorial by going to the "[Tutorial Introduction](https://github.com/StarDevelopmentLLC/StarData/wiki/Tutorial-Introduction)" Page
