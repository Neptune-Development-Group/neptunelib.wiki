Here's how to create a custom config using NeptuneLib

Create yourself a new file, let's say it's called `CustomConfig ` we'll have it extend `NeptuneConfig`

To create a sub category you can either create a new file or put it in the same file, up to you

But create a new class and implement NeptuneSubConfig and then follow the example below to add it to your config

You can use the `CustomName` annotation to add a custom name for your yaml value

And you can use the `ConfigComment` annotation to add a custom comment for your yaml value
```java
public class CustomConfig extends NeptuneConfig {

    public CustomServerConfig server = new CustomServerConfig();
    public CustomClientConfig client = new CustomClientConfig();
    @CustomName("Tardis Resync Delay")
    @ConfigComment("Delay in seconds between resyncing the tardis")
    public double ASK_DELAY = 1.0;

    @CustomName("Force Sync Delay")
    @ConfigComment("Delay in seconds between forcing a resync")
    public double force_sync_delay = 10;

    public static class CustomServerConfig implements NeptuneSubConfig {
        @CustomName("Search Height")
        @ConfigComment("Height of the search area in the server")
        public int SEARCH_HEIGHT = 64;
    }

    public static class CustomClientConfig implements NeptuneSubConfig {
        @CustomName("Interior Hum Volume")
        @ConfigComment("Volume of the interior hum")
        public float INTERIOR_HUM_VOLUME = 0.2f;

        @CustomName("Allow Custom Menu")
        @ConfigComment("Show the custom menu if true")
        public boolean CUSTOM_MENU = true;
    }
}
```