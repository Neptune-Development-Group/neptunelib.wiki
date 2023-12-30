To register a new block you can do it this way

``` Java
package com.neptunedevelopmentteam.neptunelib.test;

import com.neptunedevelopmentteam.neptunelib.core.blocksettings.NeptuneBlockSettings;
import com.neptunedevelopmentteam.neptunelib.core.init_handlers.NeptuneBlockInit;
import com.neptunedevelopmentteam.neptunelib.core.itemsettings.NeptuneItemSettings;
import net.minecraft.block.Block;

public class BlockInit implements NeptuneBlockInit {

    public static final Block testBlock = new Block(new NeptuneBlockSettings().addItemSettings(
            new NeptuneItemSettings()
    ));
}
```

If you do not include the `.addItemSettings()` then it won't include an item for this Block

You still have to add this to your main class on it's init function
``` Java
NeptuneInitHandler.register(BlockInit.class, "neptunelib");
```

You can add the `@CustomName(value = "custom_name")` annotation do add a custom id for the block