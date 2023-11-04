## Installation
Navigate to the [AxiusCore spigot page](https://www.spigotmc.org/resources/axiuscore.102852/), or the [releases page on GitHub](https://github.com/BenKeoghCGD/AxiusCore/releases), and download the latest stable build of AxiusCore.
The core will be downloaded as a `.jar` file, and must be placed in the `plugins` folder of your server.

### Maven Repository
If you wish to use AxiusCore as the base of your plugin, add my maven repository to your project;

```xml
<repositories>
    <!-- This adds the AxiusCore Maven repository to the build -->
    <repository>
        <id>AxiusCore</id>
        <url>https://maven.benkeoghcgd.co.uk/</url>
    </repository>
</repositories>

<!-- ... -->

<dependencies>
<!-- This adds the AxiusCore artifact to the build -->
    <dependency>
        <groupId>uk.co.benkeoghcgd.api</groupId>
        <artifactId>AxiusCore</artifactId>
        <version>latest</version>
        <scope>provided</scope>
    </dependency>
</dependencies>
```

The most up-to-date repository and dependency data can be found on the [benkeoghcgd maven homepage](https://maven.benkeoghcgd.co.uk/).

### Non-Maven
What are you doing! Maven is a really useful resource for us developers :)
Now you've been told, you'll either convert your project to Maven pronto or add the AxiusCore plugin as a library in your IDE

### Prerequisites
Make sure you're using `Java 17` and load your server as usual. Check console for any errors before developing with the downloaded build.
If all steps have been followed correctly, your server should boot up normally; This is when you can begin development.

## Usage
Using AxiusCore was designed to be quick and efficient - but this is on the premise you have decent understanding of
Java as a language, as well as common programming practices, such as inheritance.