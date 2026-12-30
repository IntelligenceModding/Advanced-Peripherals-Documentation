# Smart Glasses

> [!NOTE]
>
> **Picture**
>
> [![!Image of the Smart Glasses item](<https://docs.advanced-peripherals.de/177/img/previews/smart_glasses.png>)](<https://docs.advanced-peripherals.de/177/img/previews/smart_glasses.png>)

The Smart Glasses (and Netherite Smart Glasses) can be used as an advanced pocket computer worn on the head (helmet slot or Curios head slot), equipped with up to 5 peripherals and 6 [modules](<https://docs.advanced-peripherals.de/177/modules/index.md>)!

You can open Smart Glasses while holding them (Sneak + Right-Click), or access Smart Glasses worn on the head via a [Smart Glasses Interface](<https://docs.advanced-peripherals.de/177/items/smart_glasses_interface/index.md>).  
Use the built-in `glasses_modules` program to inspect installed modules, or access them in Lua via `smartglasses.modules`.  
When combined with a [Smart Chestplate](<https://docs.advanced-peripherals.de/177/items/smart_chestplate/index.md>), `smartglasses` also exposes programmable Smart Hand APIs.

The `smartglasses` API exists and only exists on Smart Glasses. You may use it to detect if your script is currently running on Smart Glasses.

---

## Functions

### isEquipped

```text
isEquipped() -> boolean
```

check if the Smart Glasses is currently on an entity's head.

---

### getOwner

```text
getOwner() -> table | nil
```

Returns the wearer's [entity](<https://docs.advanced-peripherals.de/177/guides/lua_objects/index.md#entity>) data if the Smart Glasses currently have one, or `nil`.

---

## Changelog/Trivia

**0.8**  
Completely reworked AR Goggles and renamed it to Smart Glasses

**0.5b**  
Added the AR Controller and AR Goggles, made by Olfi01\#6413
