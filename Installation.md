#### Installation

```
# Installation

## Building with Bazel

To build `adblib` using Bazel, you can use the following command:

```shell
bazel build //:adblib
```

## Building with Gradle

To use `adblib` with Gradle, add the following to your `build.gradle.kts`:

```kotlin
dependencies {
    implementation("com.android.adblib:adblib:<latest-version>")
}
```

Then build your project with:

```shell
./gradlew build
```

## Using JitPack

To use `adblib` in your project via JitPack, add the following to your `build.gradle.kts` or `build.gradle` file:

### Add the JitPack repository:

#### In `build.gradle.kts`:

```kotlin
repositories {
    mavenCentral()
    maven { url = uri("https://jitpack.io") }
}
```

#### In `build.gradle`:

```groovy
repositories {
    mavenCentral()
    maven { url 'https://jitpack.io' }
}
```

### Add the dependency:

#### In `build.gradle.kts`:

```kotlin
dependencies {
    implementation("com.github.DevOculus-Meta-Quest:AdbLib-Google-PlatformTools:v1.0.0")
}
```

#### In `build.gradle`:

```groovy
dependencies {
    implementation 'com.github.DevOculus-Meta-Quest:AdbLib-Google-PlatformTools:v1.0.0'
}
```

Replace `v1.0.0` with the latest version tag of the library.
```
