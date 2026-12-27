# Blocks with Scroll Value Behaviours

> [!TIP]
>
> **Available in all versions**

This integration works for all blocks with any type of scroll value behaviour. Like the Speed Controller and Creative Motor.

> [!NOTE]
>
> **Info**
>
> This integration only works for Speed based scroll value behaviour blocks. So this will not work for blocks like the Smart Funnel.

> [!WARNING]
>
> **Requirement**
>
> Requires the [Create](<https://www.curseforge.com/minecraft/mc-mods/create>) mod to be installed

---

| Peripheral Name | Interfaces with | Has events | Introduced in |
| --- | --- | --- | --- |
| scrollBehaviourEntity<br>speedController (1.16) | Scroll Value Behaviour blocks | No | 0.7.16 |

---

## Functions

### getTargetSpeed

```text
getTargetSpeed() -> number
```

Returns the target behaviour value of the block.

---

### setTargetSpeed

```text
setTargetSpeed(value: number) -> boolean
```

Sets the target behavious value of the block to the given `value`.  
Returns whether or not the value was successfully set.

---

## Changelog/Trivia

**0.7.16**  
Added Create integration
