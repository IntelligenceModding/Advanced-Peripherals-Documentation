# Blocks with Scroll Value Behaviours

> [!TIP]
>
> **Available in all versions**

This integration works for any Create block with a scroll value behaviour (such as Speed Controller, Creative Motor, Smart Funnel, etc.).

> [!WARNING]
>
> **Requirement**
>
> Requires the [Create](<https://www.curseforge.com/minecraft/mc-mods/create>) mod to be installed

---

| Peripheral Name | Interfaces with | Has events | Introduced in |
| --- | --- | --- | --- |
| scroll\_behaviour | Scroll Value Behaviour blocks | No | 0.7.16 |

---

## Functions

### getScrollValue

```text
getScrollValue() -> number
```

Returns the target behaviour value of the block.

---

### setScrollValue

```text
setScrollValue(value: number) -> nil
```

Sets the target behaviour value of the block to the given `value`.

---

## Changelog/Trivia

**0.7.16**  
Added Create integration
