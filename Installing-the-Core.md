## Installation
Navigate to the [AxiusCore spigot page](https://www.spigotmc.org/resources/axiuscore.102852/), or the [releases page on GitHub](https://github.com/BenKeoghCGD/AxiusCore/releases), and download the latest stable build of AxiusCore.
The core will be downloaded as a `.jar` file, and must be placed in the `plugins` folder of your server.

### Adding to IntelliJ
The plugin should be added to your projects libraries, by selecting `FILE > PROJECT STRUCTURE` and navigating to `LIBRARIES`.

From here, select the `+` at the top of the dialogue box, and locate your AxiusCore build.

### Adding to Eclipse
We don't use Eclipse unfortunately! Luckily for you, though, Spigot has a [wiki page](https://www.spigotmc.org/wiki/creating-a-blank-spigot-plugin-in-eclipse/) dedicated to the first steps of plugin development; the process is the same, add both the latest Spigot API build
along-side your download of AxiusCore.

### Prerequisites
Make sure you're using `Java 17` and load your server as usual. Check console for any errors before developing with the downloaded build.
If all steps have been followed correctly, your server should boot up normally; This is when you can begin development.

## Usage
Using AxiusCore was designed to be quick and efficient - but this is on the premise you have decent understanding of
Java as a language, as well as common programming practices, such as inheritance.