### GUIs!
GUIs are a staple-point of most plugins, and a headache for all developers. Well... besides you now, obviously.
#### Creating the GUI class
Create a new class, preferably in a new sub-package called "GUIs", and make this new class extend the `GUI` class, and your IDE will prompt you to import the required functions:
```java
public class ExampleGUI extends GUI {
    public ExampleGUI(AxiusPlugin instance, int rows, String title) {
        super(instance, rows, title);
        
        // must include yourself, at the end:
        Populate();
    }

    @Override
    protected void Populate() {
        
    }

    @Override
    protected void onInvClick(InventoryClickEvent e) {

    }
}
```
In the constructor, you must specify the plugin, number of rows and the title of the window, and AT THE END you MUST populate the window.

Running the super generates a new Inventory type called `container` which can be called upon at any time as a normal inventory. Inside the populate function, you would call
```java
container.addItem(ItemStack... items);
```

#### Creating a GUI Item
Unless you have your own way of making items, or have a really specific need to generate an item a certain way (we've all been there), I have included an itemstack generation function found from StackOverflow at some point in the past which ive used for years. Its really numbed down, and great for first time users:
```java
public static ItemStack createGuiItem(final Material material, final String name, final String... lore);
```

#### Example GUI Class (GUIHomes)
```java
public class HomesGUI extends GUI {
    // Removed variables to conserve space

    public HomesGUI(AxiusPlugin plugin, HomesYML homesYML, Player sndr, int i) {
        super(plugin, i, plugin.getNameFormatted() + "§7 Your homes.");

        p = sndr;
        main = (GUIHomes) plugin;
        data = homesYML;
        Populate();
    }

    @Override
    protected void Populate() {
        data.refresh();
        for(String s : data.getPlayerHomes(p)) {
            String[] parts = s.split(";");
            Location loc = HomesYML.stringToLocation(parts[1]);
            Material mat = Material.BARRIER; // DEFAULT MATERIAL SHOULD ONLY SHOW ON ERROR
            
            // removed per-world material type to conserve space

            String[] loreLinesRaw = LocationToString(loc).split(", ");
            ItemStack itm = createGuiItem(mat, "§3§l" + parts[0].toUpperCase(), "§7" + loreLinesRaw[0], "§7" + loreLinesRaw[1], "§7" + loreLinesRaw[2], "", "§aLeft-Click to Teleport", "§cRight-Click to Delete");
            homes.put(itm, loc);
            container.addItem(itm);
        }
    }

    @Override
    protected void onInvClick(InventoryClickEvent inventoryClickEvent) {
        // removed inventory events to conserve space. this function works as
        // you'd expect. google how to run inventory events.
    }
}
```
#### Showing the player a GUI
This example below shows how to show a player a GUI, in the instance of a command:
```java
// inventory size calculated prior to super()
HomesGUI gui = new HomesGUI(plugin, homesYML, (Player)sndr, GUIAssets.getInventorySize(homes.size()) / 9);
// #show(Player player);
gui.show((Player) sndr);
```

#### GUI Assets
Included in the library are multiple GUI-related functions,
##### Head Generation
```java
public static ItemStack GenHead(String name);
public static ItemStack GenHead(Player p);
```
##### PlayerHead Cache
The following collections contain the playerheads of the players on the server,
```java
public final static HashMap<Player, ItemStack> PLAYERHEADS = new HashMap<>();
public final static HashMap<ItemStack, Player> PLAYERHEADS_INV = new HashMap<>();
```
In all honesty - this isn't tested outside of AxiusCore itself, but should still work. If not;
create a new listener to listen to join and leave events, and register/deregister the player there;
```java
public static void registerPlayer(Player p);
public static void unregisterPlayer(Player p);
```

##### Decorative heads
the GUIAssets class contains a function for generating decorative heads, and stores them here:
```java
public final static HashMap<String, ItemStack> DECORHEADS = new HashMap<>();
```

```md
Decorative heads:
- question
- exclamation
- arrowright
- arrowleft
- arrowup
- arrowdown
```

##### Issues with GUIAssets
Any issues with the GUIAssets class, please make an issue request and i'll take a look as soon as I can.