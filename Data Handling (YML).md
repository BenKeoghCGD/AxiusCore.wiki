### Creating a Data Handler
#### Creating the class
Create a new class, extending the DataHandler class. your IDE will prompt you to import the required functions, as such:
```java
public class ExampleDataHandler extends DataHandler {
    public ExampleDataHandler(JavaPlugin instance) {
        super(instance, "Example"); // File saves as Example.yml
    }

    @Override
    protected void saveDefaults() {
        
    }
}
```
#### Setting data
```java
public void setData(String Key, Object value); // Override defaults to true
public void setData(String key, Object value, boolean override);
```

When setting default data, say when you generate a new data file, always specify FALSE as the override. otherwise, your file will forever reset to default.

#### Getting data
##### Lists
```java
FileConfiguration fileConfig = YamlConfiguration.loadConfiguration(file);
var = fileConfig.getList(path);
```

##### Standard Types
```java
YourDataHandlerClass.data.get("path");
```
Returns an Object type, that can be cast to boolean, String, int, float, double, etc.

##### Anything else
```java
FileConfiguration fileConfig = YamlConfiguration.loadConfiguration(file);
var = fileConfig.getYourDataType(path);
```