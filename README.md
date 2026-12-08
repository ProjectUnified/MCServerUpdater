# MCServerUpdater

> This is a simple program that will check for updates to Minecraft server jar and download them if they are available.

## Download

Download the latest version of MCServerUpdater
from [here](https://github.com/ProjectUnified/MCServerUpdater/releases)

## Arguments

```
Option                           Description
------                           -----------
--help                           Get the list of arguments
--projects                       Get the list of projects
--output <String>                The output file path (default: server.jar)
--project <String>               The project to download (default: paper)
--version <String>               The project version (default: default)
```

## Examples

* List all available projects
    * `java -jar MCServerUpdater.jar --projects`
* Download the latest build of Paper
    * `java -jar MCServerUpdater.jar`
    * `java -jar MCServerUpdater.jar --project paper`
* Download the latest build of Paper and save it to the file `server.jar`
    * `java -jar MCServerUpdater.jar --output server.jar`
    * `java -jar MCServerUpdater.jar --project paper --output server.jar`
* Download the latest build of Paper 1.17.1
    * `java -jar MCServerUpdater.jar --project paper --version 1.17.1`
* Download the latest Forge for Minecraft 1.20.1
    * `java -jar MCServerUpdater.jar --project forge --version 1.20.1`

## Projects without a server jar

Forge, NeoForge and Quilt do not publish a ready to use server jar. Their installer is downloaded into the
working directory and run there, so the libraries, the run scripts and the Minecraft server jar are generated
in the working directory. The output file can be in a different directory, it is written afterwards.

The output file is a copy of the generated server jar when the version has one, so the files of the working
directory have to stay next to it. When the version has none (Forge 1.17 - 1.20.2 and NeoForge), the output
file is a small launcher jar that runs the generated `run.sh` or `run.bat` in the working directory, which
means it also works from another directory. `java -jar server.jar` starts the server in both cases, configure
the JVM arguments of those servers in `user_jvm_args.txt`.

| Project  | Minecraft version | Output file                                     |
|----------|------------------|-------------------------------------------------|
| Forge    | 1.5.2 - 1.16.5   | the generated Forge jar                         |
| Forge    | 1.17 - 1.20.2    | a launcher jar for the generated `run.sh`        |
| Forge    | 1.20.3 and newer | the generated Forge shim jar                    |
| NeoForge | 1.20.1 and newer | a launcher jar for the generated `run.sh`        |
| Quilt    | any              | the generated Quilt server launcher             |

## Use this in your projects

1. Add this as a dependency

* Maven

```xml

<dependencies>
    <dependency>
        <groupId>io.github.projectunified</groupId>
        <artifactId>mc-server-updater-lib</artifactId>
        <version>VERSION</version>
    </dependency>
</dependencies>
```

* Gradle

```groovy
dependencies {
    compileOnly(group: 'io.github.projectunified', name: 'mc-server-updater-lib', version: 'VERSION')
}
```

2. Use the `UpdateBuilder` to create, execute the update process and get the result as `UpdateStatus`

```java
import java.util.concurrent.CompletableFuture;

class Main {
  public static void main(String[] args) {
    UpdateBuilder builder = UpdateBuilder.updateProject("paper")
            .version("1.17.1")
            .outputFile("server.jar");

    // Execute the update process asynchronously
    CompletableFuture<UpdateStatus> future = builder.executeAsync();
    
    // Execute the update process synchronously
    UpdateStatus status = builder.execute();
  }
}
```

3. Do whatever you want with the `UpdateStatus`

## Additional System Properties

| Name                             | Description                                                              | Default |
|----------------------------------|--------------------------------------------------------------------------|---------|
| `MCServerUpdater.javaExecutable` | The Java executable to run external processes (Spigot, Forge, NeoForge, Quilt installers) | `java`  |