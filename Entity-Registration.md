In a similar way to adding Item settings to a block you can do this

``` Java
public class TestEntityTypes implements NeptuneEntityInit {

    public static final EntityType<TestEntity> TEST_ENTITY_TYPE = FabricEntityTypeBuilder.create(
            SpawnGroup.MISC, TestEntity::new).dimensions(EntityDimensions.changing(0.125f, 0.125f)).build();
}
```

You can add the `@CustomName(value = "custom_name")` annotation do add a custom id for the block entity