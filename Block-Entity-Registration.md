In a similar way to adding Item settings to a block you can do this

``` Java
    public class AITBlockEntityTypes implements NeptuneBlockEntityInit {

    public static BlockEntityType<TestBlockEntity> TEST_BLOCK_ENTITY_TYPE= FabricBlockEntityTypeBuilder.create(TestBlockEntity::new, AITBlocks.EXTERIOR_BLOCK).build();
}
```

You are not required to add an identifier it'll use the same ID as the block above if you do not provide one for it.
So if it wasn't provided it'd be `test_block` 

You can add the `@CustomName(value = "custom_name")` annotation do add a custom id for the block entity