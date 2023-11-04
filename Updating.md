## Utilising the Auto-Updater
AxiusCore comes packaged with the functionality to automatically update your plugin if a newer version is available from a given source.

Plugin updating is managed automatically - you only need to specify where to find the data, and the plugin will do the rest!

### Example
*From AxiusCore (preregister method)*
```java
PublicPluginData ppd = new PublicPluginData();

ppd.setPublicStatus(true);
ppd.setUpdaterMethod(UpdaterMethod.SPIGOT);
ppd.setSpigotID(102852);
ppd.setVersionSeparator(".");

SetPublicPluginData(ppd);
```

### Breaking the Example Down

#### PublicPluginData class
The PublicPluginData class provides data to the updater classes, these classes use the data given to locate the latest update, and download it if the current version is outdated.

#### #setPublicStatus(boolean value)
This method is used to determine whether or not to check for updates. If your plugin is bespoke (i.e. made for a specific server or project, not a publicly available resource), you would set this to false, and if your plugin is publicly available, you'd set this to true.

#### #setUpdaterMethod(UpdaterMethod method)
This method is used to determine which method of updating to use. As of the 1.3.2 update, I would reccomend only setting this to Spigot, as Maven and custom updaters are in the pipeline.

#### #setSpigotID(int id)
This method specifies which spigot resource to update from. Every Spigot resource URL contains your Spigot resource name and ID; heres an example of where to find each:
```
<------------URL BODY------------>|<------------------PROJECT NAME----------------->|<-ID->|
https://www.spigotmc.org/resources/guihomes-1-13-%C2%BB-1-20-manage-homes-using-guis.102909/
```

#### #setVersionSeperator(String seperator)
This method specifies a seperator string used to split the version string for comparison
i.e. setting the version seperator to "." for versions such as 1.0.0