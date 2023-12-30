In a similar way to adding Item settings to a block you can do this

``` Java
    public static final Block TEST_BLOCK = new TestBlock(NeptuneBlockSettings.create().ticksRandomly().nonOpaque().noCollision()
            .addItemSettings(new NeptuneItemSettings().group(() -> TestMod.TestGroup))
            .addBlockEntity(TestBlockEntity::new, new Identifier(TestMod.MOD_ID, "test_block_entity_type")));
```

You are not required to add an identifier it'll use the same ID as the block above if you do not provide one for it.
So if it wasn't provided it'd be `test_block` 