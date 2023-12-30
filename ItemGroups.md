To use NeptuneLib item groups you must first create an instance of the `NeptuneItemGroup` and then make sure to initialize it inside of your main startup code inside your mod
``` Java
package com.neptunedevelopmentteam.neptunelib;

import com.neptunedevelopmentteam.neptunelib.core.init_handlers.NeptuneInitHandler;
import com.neptunedevelopmentteam.neptunelib.core.itemgroup.NeptuneItemGroup;
import com.neptunedevelopmentteam.neptunelib.test.ItemInit;
import net.fabricmc.api.ModInitializer;
import net.minecraft.item.ItemStack;
import net.minecraft.item.Items;
import net.minecraft.util.Identifier;

public class Neptunelib implements ModInitializer {
    public static final NeptuneItemGroup NEPTUNELIB_ITEM_GROUP = new NeptuneItemGroup(new Identifier("neptunelib", "item_group"), new ItemStack(Items.ACACIA_FENCE));
    @Override
    public void onInitialize() {
        System.out.println("Hello World from NeptuneLib!");
        NeptuneInitHandler.register(ItemInit.class, "neptunelib");
        // Make sure blocks and items are registered BEFORE the Item Group is initialized
        NEPTUNELIB_ITEM_GROUP.initialize();
    }
}

```
and then wherever you setup your items you must do this
``` Java
public static final Item TEST_ITEM = new Item(new NeptuneItemSettings().group(() -> Neptunelib.NEPTUNELIB_ITEM_GROUP));
```
