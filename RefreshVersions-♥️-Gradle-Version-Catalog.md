![refreshVersions Version Catalog](https://user-images.githubusercontent.com/459464/178114965-3115bbc3-9522-43f1-a597-bc20742304ee.png)

With Gradle 7.4+, you can put your dependencies and versions in a central place: `gradle/libs.versions.toml`. 

The Gradle plugin **refreshVersions** enhances that experience even more:
- it can generate the version catalog and migrate your build files, if you don't use the version catalog yet
- it can show available updates for all your dependencies inside `gradle/libs.versions.toml`

{% embed https://github.com/jmfayard/refreshVersions %}

## What is a Gradle Version Catalog?

A Version Catalog is Gradle's new official way of centralizing dependencies and versions. 

Previously you may have put your dependnecies inside a `libraries.gradle` or a `buildSrc/.../Libs.kt` file:
- compared to the former, you get auto-completion in the IDE.
- compared to the latter it's more efficient because changing anything inside the `buildSrc` invalidates your all build. 

The official documentation is at https://docs.gradle.org/current/userguide/platforms.html

Since it contains much more information that you need, I will do here the short version :)

### Upgrade Gradle

```bash
# Versions Catalog are stable in Gradle 7.4 or better
$ ./gradlew wrapper --gradle-version 7.4
```

### Create a file `gradle/libs.versions.toml`

```toml
[versions]

junit-junit = "4.12"

[libraries]

junit = { group = "junit", name = "junit", version.ref = "junit-junit" }

guava = "com.google.guava:guava:30.0-jre"
```

### Sync Gradle

You can drink your coffee meanwhile ☕️

### You can now use the libraries like this in `**/build.gradle(.kts)`

```kotlin
// features/☕️/build.gradle.kts

implementation {
   implementation(libs.guava)
   testImplementation(libs.junit)
}
```

So far so good.

Next question: how are you going to update those dependencies? 

That's where [refreshVersions](https://jmfayard.github.io/refreshVersions/) comes into play.

## RefreshVersions Finds All Available Updates

> Life is too short to google for dependencies and versions

Do you like to google 42 GitHub repositories to find which one have a new version? 

Neither do we. So we created the Gradle plugin **refreshVersions** to spare you that trouble. We extracted versions from the `**/build.gradle(.kts)` files to a file `versions.properties` where we can safely add comments about available updates.  The idea was that to enable better tooling, you need to put those versions in a *computer-friendly file format*, and  **not** *in a programming language* (Kotlin or Groovy) like the `build.gradle(.kts)` files.

We are glad that Gradle now agrees with our aproach with its own `gradle/libs.versions.toml` format.

And we are now glad to announce that we bring avilable update to your TOML file!

## Setup refreshVersions

Setup refreshVersions in `settings.gradle(.kts)`: 

```kotlin
// settings.gradle(.kts)
plugins { 
    // See https://jmfayard.github.io/refreshVersions 
    id("de.fayard.refreshVersions") version VERSION
}

// optional
refreshVersions {  
    versionsPropertiesFile = file("gradle/versions.properties")  
}
```

The configuration block is optional, but if you are going to have the version catalog inside the `gradle` folder, it makes sense to put the `versions.proerties` file there.

For all the glory details, [read the friendly documentation](https://jmfayard.github.io/refreshVersions/setup/)

### Run `./gradlew refreshVersions`

Run `./gradlew refreshVersions` and refreshVersions will parse the maven repositories configured in your build, for all dependencies configured in your build.

Your file `gradle/libs.versions.toml`  will then contain suggestions of available updates:

```
[versions]

junit-junit    = "4.12"
## # available = "4.13"  
## # available = "4.13.1"

[libraries]

junit = { group = "junit", name = "junit", version.ref = "junit-junit" }

guava = "com.google.guava:guava:30.0-jre"
##                  # available:31.0-android"  
##                  # available:31.0-jre"
```

### Choose Which Libraries You Want to Update

**refreshVersions** never updates the dependencies itself. It it is always up to **you** to choose what to upgrade.

Select the text wisely and press the delete␡ key .

<img width="613" alt="image" src="https://user-images.githubusercontent.com/459464/177961207-d620470e-513a-44fb-b69a-dd189857df5a.png">

> Press delete and sync Gradle

### Clean up the missing available comments
At the end, there will probably be dependencies you don't want to update.

Run `./gradlew refreshVersionsCleanup` to remove those comments.

So far so good, but there is more if you haven't migrated to Version Catalog yet!

## RefreshVersions can Generate Your Version Catalog!

If you haven't migrated to the Version Catalog yet, and your project is large enough, writing manually the verion catalog will be error-prone and time-consuming.

**Laziness** is one of the [3 great virtues of the programmer](https://betterprogramming.pub/here-are-the-three-virtues-of-good-programmers-e561e061ea19) so you shouldn't do manually what can be done by our plugin!

Instead run `./gradlew refreshVersionsCatalog --versions --all` and enjoy life!

```bash
# Generate the versions catalog
$ ./gradlew refreshVersionsCatalog --versions --all
        modified:   gradle/versions.properties
        modified:   gradle/libs.versions.toml
```

Remember to sync Gradle after that.

Have a look at the [generated gradle/libs.versions.toml](https://gist.github.com/jmfayard/bee0fe95b29f28cec45375a3a28a661e)

But there is one step left.

You need to actually use the version catalog in your build files.

## RefreshVersions can Migrate Your Build Files !

Here again the virtue of lazyness comes in handy:

Run `./gradlew refreshVersionsMigrate --toml`  to migrate your build.

```
# Migrate your build.gradle(.kts)
$ ./gradlew refreshVersionsMigrate --toml
        modified:   build.gradle.kts
        modified:   app/build.gradle.kts        
        modified:   core/build.gradle.kts
```

## RefreshVersions can find available updates
Once you are here, you can search for updates in `gradle/libs.versions.toml` like we explained before

Run `./gradlew refreshVersions` to find available updates.

```bash
$ ./gradlew refreshVersions
        modified:   gradle/versions.properties
        modified:   gradle/libs.versions.toml
```

## Question: Are You Giving Up on the `versions.properties` File ?

No we are not. 

We are *adding* *support* for Gradle Version Catalog, we are not deprecating anything.

Part of the reason is historical, we were there before Version Catalog was a thing, and we still want to support people on Gradle < 7.4.

But the more important reason is that we think our embedded Dependency Notations are really cool.

## RefreshVersions has its own Dependency Notations
A **dependency notation** is an object like the one below embedded in the plugin:

```kotlin
object KotlinX : DependencyGroup("org.jetbrains.kotlinx") {  
 
    val coroutines = Coroutines    
    object Coroutines {  
        val core = module("kotlinx-coroutines-core")  
        val android = module("kotlinx-coroutines-android")  
        val rx3 = module("kotlinx-coroutines-rx3")  
        val test = module("kotlinx-coroutines-test")  
    }  
}
```

(That doesn't add any dependency to your build. It just makes the magic string to add the dependency easily discoverable from the IDE).

We have dependency notations like this for many very popular libraries:

[AndroidX, Arrow, Firebase, Http4k, Kodein, Koin, Kotlin, KotlinX, Ktor, ReactiveX, Splitties, Spring, Square, Testing Libraries](https://github.com/jmfayard/refreshVersions/tree/main/plugins/dependencies/src/main/kotlin/dependencies)

So what's the difference?

The experience of working with Version Cataloy is something like this:
1) Google library
2) Copy/paste in the toml file
3) Choose a key
4) Google librar's latest version
5) Copy paste
6) Sync
7) Repeat steps 1 to 6 for all your 42 libraries
8)  Add libraries in the build file
9) Sync

On the other hand, the experience with refreshVersions dependency notations is like this:

8) Add libraries in the build file
9) Sync

{% embed https://www.youtube.com/watch?v=VhYERonB8co %}

So we think that dependencies notations are more convenient for popular libraries. 

And for all other libraries you are covered by the version catalog. 

Best of both worlds :)

## Links

- [Gradle: Sharing dependencies with a version catalog](https://docs.gradle.org/current/userguide/platforms.html)
- [Github: refreshVersions](https://github.com/jmfayard/refreshVersions)
- [refreshVersions website](https://jmfayard.github.io/refreshVersions/)

That's all I've got friends!

Thanks a lot, and don't hesitate sharing your feedback here!