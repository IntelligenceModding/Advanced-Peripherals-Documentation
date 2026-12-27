# Hotkey Module

> [!NOTE]
>
> **Picture**
>
> [![!Image of the Hotkey Module item](<https://docs.advanced-peripherals.de/0.8/img/previews/hotkey_module.png>)](<https://docs.advanced-peripherals.de/0.8/img/previews/hotkey_module.png>)

The Hotkey Module listens to the glasses hotkey that players bind in their client settings (default: `G`).  
This module has no module-specific functions (only the common [`getId()`](<https://docs.advanced-peripherals.de/0.8/modules/index.md#getid>) and [`getAlias()`](<https://docs.advanced-peripherals.de/0.8/modules/index.md#getalias>) methods).

| Module ID | Alias |
| --- | --- |
| `advancedperipherals:hotkey` | `nil` |

---

## Events

### glasses\_key\_pressed

Fires when the player **releases** the hotkey after holding it for at least 1 tick (50ms).

**Values:**

1. `keyBind: string` The hotkey the player bound to.
2. `keyPressDuration: number` The duration the hotkey was held down, in milliseconds.

```lua
local event, keyBind, keyPressDuration = os.pullEvent("glasses_key_pressed")
print("The hotkey " .. keyBind .. " pressed for " .. keyPressDuration .. "ms")
```

---

## Changelog/Trivia

**0.8**  
Added Hotkey Module
