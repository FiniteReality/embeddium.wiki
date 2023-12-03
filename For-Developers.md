If you wish to include Embeddium in your development environment (e.g. for debugging a compatibility issue with your mod, or to add integration using an API) you can now do so easily using the Maven information below.

**Please use this responsibly and avoid writing mixins into Embeddium internals. These mixins will likely break with Embeddium updates and cause unnecessary support burden for both you and me. If you need to mixin to Embeddium to add some functionality, please talk to me first so I can determine whether adding an API would be a better choice.**

Huge thanks to Jared for hosting Embeddium builds on his Maven repository. They can be accessed by adding the lines below to your Gradle buildscript. You can find a listing of all published Maven identifiers and versions [here](https://maven.blamejared.com/org/embeddedt/); the examples below are for 1.20.1 & 1.20.2.

```gradle
repositories {
    maven {
        url "https://maven.blamejared.com"
    }
}

dependencies {
    // Example for ForgeGradle
    implementation fg.deobf("org.embeddedt:embeddium-1.20.1:0.2.11-git.23aedfb+mc1.20.1")
    // Example for Architectury Loom
    modImplementation("org.embeddedt:embeddium-1.20.1:0.2.11-git.23aedfb+mc1.20.1")
    // Example for NeoGradle 7+
    implementation("org.embeddedt:embeddium-1.20.2:0.2.11-git.9f6321d+mc1.20.2")
}
```