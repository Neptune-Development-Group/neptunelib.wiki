To use NeptuneLib item groups you must first create an instance of the `NeptuneItemGroup` and then make sure to initialize it inside of your main startup code inside your mod
``` Java
public class Neptunelib implements ModInitializer {
    public static final NeptuneItemGroup myItemGroup = new NeptuneItemGroup(new Identifier("my_mod", "item_group"), new ItemStack(Items.ACACIA_FENCE));
    @Override
    public void onInitialize() {
        System.out.println("Hello World from NeptuneLib!");
        myItemGroup.initialize();
    }
}
```
and then wherever you setup your items you must do this
``` Java
public static final Item TARDIS_ITEM = new TardisItemBuilder(new NeptuneItemSettings().group(AITMod.AIT_ITEM_GROUP).maxCount(1));
```
