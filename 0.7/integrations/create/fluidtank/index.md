# Fluid Tank

> [!TIP]
>
> **Available in versions 1.18+**

> [!NOTE]
>
> **Picture**
>
> [![!Image of the Fluid Tank block](<https://docs.advanced-peripherals.de/0.7/img/previews/fluid_tank.png>)](<https://docs.advanced-peripherals.de/0.7/img/previews/fluid_tank.png>)

A Fluid Tank is a multiblock structure which can hold fluids. With each block being able to hold 8 buckets worth.

> [!WARNING]
>
> **Requirement**
>
> Requires the [Create](<https://www.curseforge.com/minecraft/mc-mods/create>) mod to be installed

---

| Peripheral Name | Interfaces with | Has events | Introduced in |
| --- | --- | --- | --- |
| fluidTank | Fluid Tank block | No | 0.7.16 |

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
| capacity: `number` | The maximum amount of fluid the tank can hold |
| amount: `number` | The amount of fluid in the tank |
| fluid: `string` | The registry name for the tank's current fluid |
| isBoiler: `boolean` | If the tank is part of a boiler |

---

## Changelog/Trivia

**0.7.16**  
Added Create integration
