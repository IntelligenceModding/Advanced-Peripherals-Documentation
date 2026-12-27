# Mana Spreader

> [!CAUTION]
>
> **Not Available in 0.8 (1.21.1)**
>
> Botania integration is currently not available in Advanced Peripherals 0.8 (`1.21.1`). This page is kept for historical reference.

> [!NOTE]
>
> **Picture**
>
> [![!Image of the Mana Spreader block](<https://docs.advanced-peripherals.de/0.8/img/previews/mana_spreader.png>)](<https://docs.advanced-peripherals.de/0.8/img/previews/mana_spreader.png>)

Mana Spreaders are used to transfer mana from one source to another.

> [!WARNING]
>
> **Requirement**
>
> Requires the [Botania](<https://www.curseforge.com/minecraft/mc-mods/botania>) mod to be installed

---

| Peripheral Name | Interfaces with | Has events | Introduced in |
| --- | --- | --- | --- |
| mana\_spreader | Mana Spreader block | No | 0.6b |

---

## Functions

### getMana

```text
getMana() -> number
```

Returns the amount of mana stored in the spreader.

---

### getMaxMana

```text
getMaxMana() -> number
```

Returns the maximum amount of mana that the spreader can hold.

---

### isEmpty

```text
isEmpty() -> boolean
```

Returns true if the Mana Spreader is empty.

---

### isFull

```text
isFull() -> boolean
```

Returns true if the Mana Spreader is full.

---

### getVariant

```text
getVariant() -> string
```

Returns the variant of the Mana Spreader.

---

### getBounding

```text
getBounding() -> table
```

Returns the coordinates of the Mana Spreader's target.

#### Properties

| table | Description |
| --- | --- |
| x: `number` | The x coordinate |
| y: `number` | The y coordinate |
| z: `number` | The z coordinate |

---

> [!TIP]
>
> **Available in versions \>=1.20.1-0.7.39r**

### hasLens

```text
hasLens() -> boolean
```

Returns true if the Spreader has a lens.

---

> [!TIP]
>
> **Available in versions \>=1.20.1-0.7.39r**

### getLens

```text
getLens() -> table
```

Returns the current lens item as a table.

---

## Changelog/Trivia

**1.20.1-0.7.39r**  
Ported Botania integration to 1.20.1  
Added `getLens()` and `hasLens()`

**0.7.16**  
Ported Botania integration to 1.18

**0.6b**  
Added integration for Botania
