---
comments: true
tags:
  - smart-glasses
  - 0.8-new
  - events
---

# Hotkey Module

!!! picture inline end
    ![!Image of the Hotkey Module item](../img/previews/hotkey_module.png){ align=right }

The Hotkey Module listens to the glasses hotkey that players bind in their client settings (default: `G`).  
This module has no module-specific functions (only the common [`getId()`](./index.md#getid) and [`getAlias()`](./index.md#getalias) methods).

| Module ID | Alias |
| --------- | ----- |
| `advancedperipherals:hotkey` | `nil` |

---

## Events

### glasses_key_pressed

Fires when the player **releases** the hotkey after holding it for at least 1 tick (50ms).

**Values:**

1. `keyBind: string` The hotkey the player bound to.
2. `keyPressDuration: number` The duration the hotkey was held down, in milliseconds.

```lua linenums="1"
local event, keyBind, keyPressDuration = os.pullEvent("glasses_key_pressed")
print("The hotkey " .. keyBind .. " pressed for " .. keyPressDuration .. "ms")
```

---

## Changelog/Trivia

**0.8**  
Added Hotkey Module
