# Fluid Tank

> [!TIP]
>
> **Available in versions 1.18+**

> [!NOTE]
>
> **Picture**
>
> [![!Image of the Fluid Tank block](<https://docs.advanced-peripherals.de/176/img/previews/fluid_tank.png>)](<https://docs.advanced-peripherals.de/176/img/previews/fluid_tank.png>)

A Fluid Tank is a multiblock structure which can hold fluids. With each block being able to hold 8 buckets worth.

> [!WARNING]
>
> **Requirement**
>
> Requires the [Create](<https://www.curseforge.com/minecraft/mc-mods/create>) mod to be installed

---

| Peripheral Name | Interfaces with | Has events | Introduced in |
| --- | --- | --- | --- |
| fluid\_tank | Fluid Tank block | No | 0.7.16 |

---

## Functions

### info

```text
info() -> table
```

Returns a table with information about the Fluid Tank.

#### Properties

| info | Description |
| --- | --- |
| size: `number` | The size of the tank |
| capacity: `number` | The maximum amount of fluid the tank can hold |
| fluid: `table?` | The [Fluid Stack](<https://docs.advanced-peripherals.de/176/guides/lua_objects/index.md#fluid-stack>) in the tank, or `nil` if empty |
| boiler: `table` | Boiler information (see below) |

#### Boiler Properties

| boiler | Description |
| --- | --- |
| active: `boolean` | Whether the boiler is active |
| supply: `number` | Boiler water supply |
| activeHeat: `number` | Active heat level |
| passiveHeat: `boolean` | Whether passive heat is present |
| engines: `number` | Number of attached steam engines |

---

## Changelog/Trivia

**0.7.16**  
Added Create integration
