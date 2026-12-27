---
comments: true
tags:
  - item
  - 0.8-new
  - smart-glasses
---

# Smart Glasses

!!! picture inline end
    ![!Image of the Smart Glasses item](../img/previews/smart_glasses.png){ align=right }

The Smart Glasses (and Netherite Smart Glasses) can be used as an advanced pocket computer worn on the head (helmet slot or Curios head slot),
equipped with up to 5 peripherals and 6 [modules](../modules/index.md)!

You can open Smart Glasses while holding them (Sneak + Right-Click), or access Smart Glasses worn on the head via a [Smart Glasses Interface](./smart_glasses_interface.md).  
Use the built-in `glasses_modules` program to inspect installed modules, or access them in Lua via `smartglasses.modules`.  
When combined with a [Smart Chestplate](./smart_chestplate.md), `smartglasses` also exposes programmable Smart Hand APIs.

The `smartglasses` API exists and only exists on Smart Glasses. You may use it to detect if your script is currently running on Smart Glasses.

---

## Functions

### isEquipped
```
isEquipped() -> boolean
```

check if the Smart Glasses is currently on an entity's head.

---

### getOwner
```
getOwner() -> table | nil
```

Returns the wearer's [entity](../guides/lua_objects.md#entity) data if the Smart Glasses currently have one, or `nil`.

---

## Changelog/Trivia

**0.8**  
Completely reworked AR Goggles and renamed it to Smart Glasses

**0.5b**  
Added the AR Controller and AR Goggles, made by Olfi01#6413
