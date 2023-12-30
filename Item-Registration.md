To easily register new items without going through the default registration handler do this

``` Java
package com.neptunedevelopmentteam.neptunelib.test;

import com.neptunedevelopmentteam.neptunelib.Neptunelib;
import com.neptunedevelopmentteam.neptunelib.core.init_handlers.NeptuneItemInit;
import com.neptunedevelopmentteam.neptunelib.core.itemsettings.NeptuneItemSettings;
import net.minecraft.item.Item;

public class ItemInit implements NeptuneItemInit {
    public static final Item TEST_ITEM = new Item(new NeptuneItemSettings().group(() -> Neptunelib.NEPTUNELIB_ITEM_GROUP));
}
```

And then in your main class in your initialization function add this line, replace neptunelib with your mod's ID
``` Java
NeptuneInitHandler.register(ItemInit.class, "neptunelib");
```

 You can add the `@CustomName(value = "custom_name")` annotation do add a custom id for the item