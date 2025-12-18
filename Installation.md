NpcApi-Paper is available via **JitPack**.

You have 2 common ways to use it:

## 1) Plugin Dependency (Recommended)
Install the companion plugin:
- NpcPlugin-Paper: https://modrinth.com/plugin/npc-plugin

Then add NpcApi-Paper as `compileOnly/provided` in your plugin project.

### Maven
```xml
<repositories>
  <repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
  </repository>
</repositories>

<dependency>
  <groupId>com.github.Eisi05</groupId>
  <artifactId>NpcApi-Paper</artifactId>
  <version>1.21.x-17</version>
  <scope>provided</scope>
</dependency>
```

### Gradle
```gradle
repositories {
  mavenCentral()
  maven { url "https://jitpack.io" }
}

dependencies {
  compileOnly "com.github.Eisi05:NpcApi-Paper:1.21.x-17"
}
```

### Declare plugin dependency
NpcApi-Paper checks permissions like `npc.admin` and relies on its lifecycle being initialized.
If you use the separate plugin, declare a dependency on `NpcPlugin-Paper` in your Paper plugin yaml.

(Example format from your README:)
```yaml
dependencies:
  server:
    - name: NpcPlugin-Paper
      required: true
```

## 2) Shaded Dependency
If you want to bundle the API inside your plugin jar, use `implementation` instead of `compileOnly`.

### Maven
```xml
<repositories>
  <repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
  </repository>
</repositories>

<dependency>
  <groupId>com.github.Eisi05</groupId>
  <artifactId>NpcApi-Paper</artifactId>
  <version>1.21.x-17</version>
</dependency>
```

### Gradle
```gradle
repositories {
  mavenCentral()
  maven { url "https://jitpack.io" }
}

dependencies {
  implementation "com.github.Eisi05:NpcApi-Paper:1.21.x-17"
}
```

### Important
If you shade/bundle the API, you must initialize and disable it in your plugin main class (see Quickstart).
