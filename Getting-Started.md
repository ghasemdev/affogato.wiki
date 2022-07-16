# Download
### Gradle Setup

Step 1. Add the JitPack repository to your `build.gradle` file

```
allprojects {
    repositories {
        ...
        maven { url 'https://jitpack.io' }
    }
}
```

Step 2. Add the dependency

```
dependencies {
    implementation 'com.github.ghasemdev.affogato:AFFOGATO_MODULE:AFFOGATO_VERSION'
}
```

***

### Maven Setup

Step 1. Add the JitPack repository to your `build.gradle` file

```
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>
```

Step 2. Add the dependency

```
<dependency>
    <groupId>com.github.ghasemdev.affogato</groupId>
    <artifactId>AFFOGATO_MODULE</artifactId>
    <version>AFFOGATO_VERSION</version>
</dependency>
```

# Getting Started
More on the [Unit](https://github.com/ghasemdev/affogato/wiki/Unit)

Or... back to [Introduction](https://github.com/ghasemdev/affogato/wiki/Home)