---
comments: true
tags:
  - smart-glasses
  - 0.8-new
---

# Night Vision Module

!!! picture inline end
    ![!Image of the Night Vision Module item](../img/previews/night_vision_module.png){ align=right }

The Night Vision Module provides an infinite night vision effect to the wearer.  
The night vision effect is enabled by default.

Disabling the Night Vision Module clears any active Night Vision effect once, without preventing the player from drinking Night Vision potions afterward.

| Module ID | Alias |
| --------- | ----- |
| `advancedperipherals:night_vision` | `"nightVision"` |

---

## Functions

### isNightVisionEnabled
```
isNightVisionEnabled() -> boolean
```

Returns if the night vision effect is enabled.

---

### enableNightVision
```
enableNightVision(enable: boolean) -> nil
```

If passed value is `true`, it enables the continuous night vision effect; `false` disables the module and clears the current night vision effect once.

---

## Changelog/Trivia

**0.8**  
Added Night Vision Module
