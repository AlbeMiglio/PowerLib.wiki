# Adding PowerLib to your project

The API artifact is published to the [JitPack](https://jitpack.io/) official repository.

## Maven

If you're using Maven, simply add these lines to the `repositories` and `dependencies` section of your POM.

````xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io/</url>
    </repository>
</repositories>

<dependencies>
    <dependency>
        <groupId>it.albemiglio.PowerLib</groupId>
        <artifactId>PowerLib</artifactId>
        <version>1.1.1</version>
        <scope>provided</scope>
    </dependency>
</dependencies>
````

## Gradle

If you're using Gradle, you need to add these lines to your `build.gradle` script.

```gradle
repositories {
    maven {
        url "https://jitpack.io/"
    }
}

dependencies {
    compile 'it.albemiglio.PowerLib:PowerLib:1.1.4'
}
```

## Manual

If you want to manually add the PowerLib dependency to your classpath, you can obtain the jar by:

1. Navigating to the [Releases' section](https://github.com/AlbeMiglio/PowerLib/releases/);
2. Selecting the version you wish to use;
3. Downloading the jar titled `PowerLib-x.x.x.jar`;
4. Importing it locally in your Java project.