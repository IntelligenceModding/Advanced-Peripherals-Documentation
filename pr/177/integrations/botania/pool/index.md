# Mana Pool

> [!CAUTION]
>
> **Not Available in 0.8 (1.21.1)**
>
> Botania integration is currently not available in Advanced Peripherals 0.8 (`1.21.1`). This page is kept for historical reference.

> [!NOTE]
>
> **Picture**
>
> [![!Image of the Mana Pool block](<https://docs.advanced-peripherals.de/177/img/previews/mana_pool.png>)](<https://docs.advanced-peripherals.de/177/img/previews/mana_pool.png>)

Mana Pools are used to store mana. They are also used to craft items.

> [!WARNING]
>
> **Requirement**
>
> Requires the [Botania](<https://www.curseforge.com/minecraft/mc-mods/botania>) mod to be installed

---

| Peripheral Name | Interfaces with | Has events | Introduced in |
| --- | --- | --- | --- |
| mana\_pool | Mana Pool block | No | 0.6b |

---

## Functions

### getMana

```text
getMana() -> number
```

Returns the amount of mana stored in the pool.

---

### getMaxMana

```text
getMaxMana() -> number
```

Returns the maximum amount of mana that the pool can hold.

---

> [!TIP]
>
> **Added in version 0.7.4r**

### getManaNeeded

```text
getManaNeeded() -> number
```

Returns the amount of mana needed to fill the pool. Equivalent to `getMaxMana() - getMana()`.

---

### isEmpty

```text
isEmpty() -> boolean
```

Returns true if the Mana Pool is empty.

---

### isFull

```text
isFull() -> boolean
```

Returns true if the Mana Pool is full.

---

> [!TIP]
>
> **Available in versions \>=1.20.1-0.7.39r**

### canChargeItem

```text
canChargeItem() -> boolean
```

Returns true if mode of the Mana Pool is set to charge the items on it.

---

> [!TIP]
>
> **Available in versions \>=1.20.1-0.7.39r**

### hasItems

```text
hasItems() -> boolean
```

Returns true if the Mana Pool has at least one item on it.

---

> [!TIP]
>
> **Available in versions \>=1.20.1-0.7.39r**

### getItems

```text
getItems() -> table
```

Returns a table with the items lying on the Mana Pool.

---

## Changelog/Trivia

**1.20.1-0.7.39r**  
Ported Botania integration to 1.20.1  
Added `getItems()`, `hasItems()` and `canChargeItem()`

**0.7.16**  
Ported Botania integration to 1.18

**0.7.4r**  
Added `getManaNeeded` to the Mana Pool integration

**0.6b**  
Added integration for Botania
