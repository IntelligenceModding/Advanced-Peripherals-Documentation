# Blaze Burner

> [!TIP]
>
> **Available in all versions**

> [!NOTE]
>
> **Picture**
>
> [![!Image of the Blaze Burner block](<https://docs.advanced-peripherals.de/0.7/img/previews/blaze_burner.png>)](<https://docs.advanced-peripherals.de/0.7/img/previews/blaze_burner.png>)

A Blaze Burner uses different fuel types to heat up things above it like basins and fluid tanks.

> [!WARNING]
>
> **Requirement**
>
> Requires the [Create](<https://www.curseforge.com/minecraft/mc-mods/create>) mod to be installed

---

| Peripheral Name | Interfaces with | Has events | Introduced in |
| --- | --- | --- | --- |
| blazeBurner | Blaze Burner block | No | 0.7.16 |

---

## Functions

### getInfo

```text
getInfo() -> table
```

Returns a table with information about the Blaze Burner.

#### Properties

| info | Description |
| --- | --- |
| fuelType: `string` | The type of fuel in the burner |
| heatLevel: `string` | The blaze burner heat level |
| remainingBurnTime: `number` | The amount of burn time left for the current fuel |
| isCreative: `boolean` | If the burner is using creative fuel |

---

## Changelog/Trivia

**0.7.16**  
Added Create integration
