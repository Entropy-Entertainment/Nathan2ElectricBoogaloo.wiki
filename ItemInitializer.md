# &lt;null/&gt;'s InitializerHelper

`InitializerHelper` is a static class with helper functions to streamline item registration in Minecraft's registry. This includes registering items, creating item groups, and adding items to existing groups. Below is a breakdown of the available methods:

- [getItemRegistryKey](#getItemRegistryKey)
- [registerItem](#registerItem)
- [getGroupRegistryKey](#getGroupRegistryKey)
- [registerItemGroup](#registerItemGroup)
- [registerToItemGroup](#registerToItemGroup)

---

## Methods

### <a name="getItemRegistryKey" /> getItemRegistryKey
Creates a new `RegistryKey` for the given item's name.

**Parameters:**
- `itemName` - The name of the item you want to generate a registry key for.
- `<T extends ModEssentials>` - Ensures that `T` always has a `MOD_ID`. This works automatically.

**Returns:**
A `RegistryKey<Item>` that can be used to register an item in Minecraft.

```java    
public static <T extends ModEssentials> RegistryKey<Item> getItemRegistryKey(String itemName) {
    return RegistryKey.of(RegistryKeys.ITEM, Identifier.of(T.MOD_ID, itemName));
}
```

---

### <a name="registerItem" /> registerItem
Registers the given item to the Minecraft `Registry`.

**Parameters:**
- `item` - The item to register.
- `registryKey` - The registry key of the item.
- &lt;T extends Item&gt; - The item class, which should extend `Item`.

**Returns:**
A newly registered `Item`.

```java
public static <T extends Item> T registerItem(T item, @NotNull RegistryKey<Item> registryKey) {
    return Registry.register(Registries.ITEM, registryKey.getValue(), item);
}
```

---

### <a name="getGroupRegistryKey" /> getGroupRegistryKey
Creates a registry key for an `ItemGroup` using the given name.

**Parameters:**
- `itemGroupName` - The name of the group you are creating.
- `<T extends ModEssentials>` - Ensures that `T` has a `MOD_ID`. This works automatically.

**Returns:**
A `RegistryKey<ItemGroup>` for the given group name.

```java
public static <T extends ModEssentials> RegistryKey<ItemGroup> getGroupRegistryKey(String itemGroupName) {
    return RegistryKey.of(Registries.ITEM_GROUP.getKey(), Identifier.of(T.MOD_ID, itemGroupName));
}
```

---

### <a name="registerItemGroup" /> registerItemGroup
Registers an `ItemGroup` to Minecraft's `Registry`.

**Parameters:**
- `group` - The `ItemGroup` to register.
- `registryKey` - The `RegistryKey<ItemGroup>` of the group being registered.

**Returns:**
A newly registered `ItemGroup`.

```java
public static ItemGroup registerItemGroup(ItemGroup group, RegistryKey<ItemGroup> registryKey) {
    return Registry.register(Registries.ITEM_GROUP, registryKey, group);
}
```

---

### <a name="registerToItemGroup" /> registerToItemGroup
Adds multiple items to an existing `ItemGroup`.

**Parameters:**
- `itemGroupKey` - The `RegistryKey<ItemGroup>` of the group.
- `items` - The `Item` objects to be added.

```java
public static void registerToItemGroup(RegistryKey<ItemGroup> itemGroupKey, Item... items) {
    for (Item item : items) {
        ItemGroupEvents.modifyEntriesEvent(itemGroupKey)
                .register((IG) -> IG.add(item));
    }
}
```