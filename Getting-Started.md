# Download
<div align='center'>
    <img src="https://cdn.spark.app/media/launchable/image/gradle_ddrgq7w_w720.png" alt="Gradle" width="800" height="400">
</div>

### Gradle Setup
If you're using of Gradle Groovy, add the following to your ```build.gradle``` file.
```
allprojects {
    repositories {
        ...
        maven { url 'https://jitpack.io' }
    }
}

dependencies {
    implementation "com.github.jakode2020:kpy-core:$kpy_version"
}
```
If you're using of Gradle Kotlin, you can add the following to your build.gradle.kts.
```
dependencies {
    implementation("com.github.jakode2020:kpy-core:$kpy_version")
}
```
***

<div align='center'>
    <img src="http://naveenautomationlabs.com/wp-content/uploads/2020/05/Kak-ustanovit-Maven-na-Ubuntu-16.04.png" alt="Maven" width="800" height="400">
</div>

### Maven Setup
If you're using of Maven, add the following to your ```build.gradle``` file.
```
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>
```
Then add the dependency
```
<dependency>
    <groupId>com.github.jakode2020</groupId>
    <artifactId>kpy-core</artifactId>
    <version>kpy_version</version>
</dependency>
```
# Getting Started


Or... back to [Introduction](https://github.com/ghasemdev/affogato/wiki/Home)