### Creating a Command
Creating a command through AxiusCore is simple, and easily broken down into 2 steps;
#### Creating the Class
Create a new sub-package called `Commands`, this is a common practice for myself, you do you. Create a class within - in this example, i will call it `ExampleCommand` - extending AxiusCommand.

```java
import uk.co.benkeoghcgd.api.AxiusCore.API.AxiusPlugin;

public class ExampleCommand extends AxiusPlugin {
```
As with before, your IDE will prompt you to implement the required functions. Compared to a normal CommandExecutor, AxiusCommand classes are identical, besides the addition of a constructor containing a super.

Here is an example of an AxiusCommand (from GUIHomes):
```java
public class homeCommand extends AxiusCommand {

    private HomesYML homesYML;

    public homeCommand(AxiusPlugin instance, HomesYML homeData) {
        // AxiusCommand(AxiusPlugin instance, boolean canConsoleRun, String Command,
        //              String description, String usage, String... aliases);
        super(instance, false,
                "home",
                "Command to view and teleport to homes",
                instance.getNameFormatted() + "§7 Incorrect Syntax: /home",
                "h", "homes");

        homesYML = homeData;
        setPermission("guihomes.home");
    }

    @Override
    public boolean onCommand(CommandSender sndr, Command command, String s, String[] args) {
        if(sndr instanceof ConsoleCommandSender) {
            sndr.sendMessage("§cThis command can only be run by players");
            return false;
        }

        List<String> homes = homesYML.getPlayerHomes((Player)sndr);

        if(homes.isEmpty()) {
            sndr.sendMessage(plugin.getNameFormatted() + "§7 You don't have any homes set.");
            return true;
        }

        HomesGUI gui = new HomesGUI(plugin, homesYML, (Player)sndr, GUIAssets.getInventorySize(homes.size()) / 9);
        gui.show((Player) sndr);

        return true;
    }
}
```
#### Adding to Collection and Register to Core
Once you have your command file created and filled, add your command to the `commands` collection, like so:
```java 
commands.add(new ExampleCommand());
```

And in your postregister function, in your main class:
```java
registerCommands();
```