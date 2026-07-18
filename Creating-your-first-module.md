This guide is written with the assumption that the reader understands how to use [Gradle](https://docs.gradle.org/current/userguide/userguide.html), the [Paper API](https://docs.papermc.io/paper/), and has basic knowledge of the Java programming language.

# Setting up project

## Adding dependency
First of all, you should add hitori as Gradle dependency. hitori is published via [JitPack](https://jitpack.io).\
Latest version: [![](https://jitpack.io/v/modoruru/hitori.svg)](https://jitpack.io/#modoruru/hitori)

```groovy
repositories {
    // ...
    maven { url 'https://jitpack.io' }
}
```

```groovy
dependencies {
    // ...
    implementation 'com.github.modoruru:hitori:version'
}
```

## Declaring module metadata
Module metadata is declared in hitori.properties file. You should place it into your `resources/` folder.

```properties
key=docs:example # Unique module ID. Works exactly as the Adventure's Key.
version=1.0 # Version of your module. Strictly formatted in SemVer format. Only global.major.minor or global.major formats are allowed.
description=Example module for hitori documentation # Module description
main=docs.example.ExampleModule # Main class of your module
package=docs.example # Base package of your module
```
Adventure's Key - https://jd.papermc.io/adventure/5.2.0/net.kyori.adventure.key/net/kyori/adventure/key/Key.html \
SemVer - https://semver.org

## Main module class
Main module class should be the same as specified in properties, `main` field. Also, main module should extend `su.hitori.api.module.Module`.

As specified in properties, example module class should look like this:
```java
package docs.example;

import su.hitori.api.module.Module;
import su.hitori.api.module.enable.EnableContext;

public final class ExampleModule extends Module {

    @Override
    public void enable(EnableContext context) {
    }

    @Override
    public void disable() {
    }

}

```

