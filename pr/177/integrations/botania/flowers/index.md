# Mana Generating Flowers

> [!CAUTION]
>
> **Not Available in 0.8 (1.21.1)**
>
> Botania integration is currently not available in Advanced Peripherals 0.8 (`1.21.1`). This page is kept for historical reference.

> [!NOTE]
>
> **Picture**
>
> [![!Images of the Flower blocks](<https://docs.advanced-peripherals.de/177/img/previews/botania_flowers.gif>)](<https://docs.advanced-peripherals.de/177/img/previews/botania_flowers.gif>)

Mana generating flowers from botania can generate mana for other recipes or rituals.

> [!WARNING]
>
> **Requirement**
>
> Requires the [Botania](<https://www.curseforge.com/minecraft/mc-mods/botania>) mod to be installed

---

| Peripheral Name | Interfaces with | Has events | Introduced in |
| --- | --- | --- | --- |
| mana\_flower | Mana flowers | No | 0.6b |

---

## Functions

### getMana

```text
getMana() -> number
```

Returns the amount of mana stored in the flower.

---

### getMaxMana

```text
getMaxMana() -> number
```

Returns the maximum amount of mana that the flower can hold.

---

### isFloating

```text
isFloating() -> boolean
```

Returns true if the flower is a floating flower.

---

### isOnEnchantedSoil

```text
isOnEnchantedSoil() -> boolean
```

Returns true if the flower is placed on enchanted soil.

---

> [!TIP]
>
> **Available in versions \>=1.20.1-0.7.39r**

### isEmpty

```text
isEmpty() -> boolean
```

Returns true if the Flower is empty.

---

> [!TIP]
>
> **Available in versions \>=1.20.1-0.7.39r**

### isFull

```text
isFull() -> boolean
```

Returns true if the Flower is full.

---

## Changelog/Trivia

**1.20.1-0.7.39r** Ported Botania integration to 1.20.1  
Added `isFull()` and `isEmpty()`

**0.7.16**  
Ported Botania integration to 1.18

**0.6b**  
Added integration for Botania
