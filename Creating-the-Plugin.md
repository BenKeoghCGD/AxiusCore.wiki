### Creating the Plugin
The first steps as normal would be to implement a plugin.yml, such as this:
```yaml
name: ExamplePlugin
main: uk.co.benkeoghcgd.api.ExamplePlugin.ExampleMain
version: 1.0.0
api-version: 1.18
author: You!
```

As far as the plugin.yml is concerned, this is LITERALLY all you need to add to begin development. Commands are added at run-time, and don't need to be declared here - the same with permissions.

Create a package leading to the main class, in this case `uk.co.benkeoghcgd.api.ExamplePlugin`, and create your main class within, in this case `ExampleMain` would be the class name.
Extend this blank class with `AxiusPlugin`, as such:

```java
import uk.co.benkeoghcgd.api.AxiusCore.API.AxiusPlugin;

public class ExampleMain extends AxiusPlugin {
```

Your IDE should prompt you to implement the following 4 functions, which break up different sections of the plugins start-up and shut-down process to co-incide with the core's functionality. For example, it is a good practice to save data on plugin disable, but some data may be saved specifically to the core. In this case, you would save your data in the `Stop()` function, prior to the plugin de-registering from the core.

With the new classes implemented, your class should look something like this:
```java
package uk.co.benkeoghcgd.api.AxiusCore.Examples;

import uk.co.benkeoghcgd.api.AxiusCore.API.AxiusPlugin;

public class ExampleMain extends AxiusPlugin {
    @Override
    protected void Preregister() {
        // Runs BEFORE the plugin registers to the core
    }

    @Override
    protected void Postregister() {
        // Runs AFTER the plugin registers to the core
    }

    @Override
    protected void Stop() {
        // Runs BEFORE the plugin de-registers to the core
    }

    @Override
    protected void FullStop() {
        // Runs AFTER the plugin de-registers to the core
    }
}
```

### The Two MOST Important Functions
#### Preregister
The pre-register task runs before the plugin registers to the core. This section should be mainly used for dependencies, files, etc.
Basically, if it can break on launch, you want it to break here.

Example Pre-register (from PremiumJoinMessage):
```java
@Override
protected void Preregister() {
    Logging.Log(this, "Running plugin pre-registry tasks");
    if(core == null) errors.add(new MissingDependException("AxiusCore"));

    Logging.Log(this, "Registering Data Files");
    cyml = new ConfigYML(this);
    pyml = new PlayersYML(this);
    gyml = new GroupsYML(this);

    Logging.Log(this, "Collecting Commands");
    commands.add(new DefaultCommand(this));
}
```

#### Postregister
The post-register task runs after the plugin registers to the core, and should be used for defining variables that could otherwise be null, registering listeners, and calling the core to register commands.

Example Post-register (from PremiumJoinMessage):
```java
@Override
protected void Postregister() {
    guiIcon = GUI.createGuiItem(GUIAssets.DECORHEADS.get("arrowdown"), "§d§lPremiumJoinMessage");
    setFormattedName("&x&f&6&0&0&f&b&lP&x&f&1&0&8&f&b&lr&x&e&c&1&0&f&b&le&x&e&7&1&8&f&b&lm&x&e&2&2&0&f&b&li&x&d&d&2&9&f&c&lu&x&d&8&3&1&f&c&lm&x&d&3&3&9&f&c&lJ&x&c&e&4&1&f&c&lo&x&c&9&4&9&f&c&li&x&c&4&5&1&f&c&ln&x&b&f&5&9&f&c&lM&x&b&a&6&1&f&c&le&x&b&5&6&a&f&d&ls&x&b&0&7&2&f&d&ls&x&a&b&7&a&f&d&la&x&a&6&8&2&f&d&lg&x&a&1&8&a&f&d&le§7 ");

    Logging.Log(this, "Registering Commands");
    registerCommands();

    Logging.Log(this, "Registering Listeners");
    getServer().getPluginManager().registerEvents(new JoinLeaveListeners(this), this);
}
```