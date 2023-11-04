## Utilising the Control Panel Offered By AxiusCore
AxiusCore works as an overarching umbrella encompassing the plugins that utilise it. This allows for the core to use functions and functionality from within another plugin, without the core having any prior knowledge of where, or what, the function is.

Here's an example (from GUIHomes);
```java
PluginInfoData pid = new PluginInfoData();

pid.addButton(GUI.createGuiItem(Material.COMMAND_BLOCK, "§3§lRELOAD CONFIG", "§7Reload the Config.yml"), 
        new PluginInfoDataButton() {
@Override
public void execute() {}

    @Override
    public void execute(CommandSender sender) {
        sender.sendMessage(getNameFormatted() + " §7Reloaded config.yml!");
        cyml.loadData();
    }
});

pid.addButton(GUI.createGuiItem(Material.WRITABLE_BOOK, "§b§lRELOAD MESSAGES", "§7Reload the Language.yml"),
        new PluginInfoDataButton() {
    @Override
    public void execute() {}

    @Override
    public void execute(CommandSender sender) {
        sender.sendMessage(getNameFormatted() + " §7Reloaded language.yml!");
        myml.loadData();
    }
});

pid.addButton(GUI.createGuiItem(Material.ENCHANTED_BOOK, "§a§lRELOAD ALL", "§7Reload the Language.yml and Config.yml files"),
        new PluginInfoDataButton() {
    @Override
    public void execute() {}

    @Override
    public void execute(CommandSender sender) {
        sender.sendMessage(getNameFormatted() + " §7Reloaded language.yml and config.yml!");
        myml.loadData();
        cyml.loadData();
    }
});

SetPluginInfoData(pid);
```
This functionality allows AxiusCore to reload the various data handlers featured in GUIHomes, through the use of the AxiusCore CP.

### Breaking Down the Example
#### PluginInfoData (PID) class
This data type is a container for information relating to the AxiusCore ControlPanel ("CP"), this data type contains mostly
data relating to the buttons present in the CP and their function.
#### PluginInfoDataButton (PIDB) class
This data type is a container for information relating to the individual buttons present in the GUI of the CP. This data type contains
entirely data relating to the individual buttons and their respective function.

#### PID#addButton(ItemStack icon, PluginInfoDataButton method)
This function adds a new icon to the button map, which is read and used to display icons within the CP

#### PIDB#execute()
This function is called upon pressing the button. This function can pass to anywhere in your plugin to interact with data, users, or the plugin itself.
#### PIDB#execute(CommandSender sender)
This function is called upon pressing the button, but is aware of who pressed the button. This function can pass to anywhere in your plugin to interact with data, users, or the plugin itself.