# Ender Cell

The Ender Cell is a block from Powah to receive, store, and send energy on specific channels of the owner. You can access the energy from anywhere.

> [!WARNING]
>
> **Requirement**
>
> Requires the [Powah](<https://www.curseforge.com/minecraft/mc-mods/powah-rearchitected>) mod to be installed

---

| Peripheral Name | Interfaces with | Has events | Introduced in |
| --- | --- | --- | --- |
| ender\_cell | Every Ender Cell block (all tiers) | No | N/A |

---

## Functions

### getStoredEnergy

```text
getStoredEnergy() -> number
```

Returns the quantity of stored energy inside the cell.

---

### getMaxEnergy

```text
getMaxEnergy() -> number
```

Returns the maximum quantity of storable energy inside the cell.

---

### getChannel

```text
getChannel() -> number
```

Returns the channel the Ender Cell is set to (0-indexed, starting at `0`).

---

### getMaxChannels

```text
getMaxChannels() -> number
```

Returns the maximum number of channels of the Ender Cell set in the Powah config file.

---

### setChannel

```text
setChannel(channel: number) -> nil
```

Sets the channel of the Ender Cell to `channel` (0-indexed, clamped to the valid range `0` to `11`).

---

## Changelog/Trivia

**1.19.2-0.X.XX.X**  
Added integration for Powah's Ender Cell
