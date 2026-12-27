---
comments: true
tags:
  - integration
  - powah
---

# Ender Cell

The Ender Cell is a block from Powah to receive, store, and send energy on specific channels of the owner. You can access the energy from anywhere.

!!! warning "Requirement"
    Requires the [Powah](https://www.curseforge.com/minecraft/mc-mods/powah-rearchitected) mod to be installed

<p class="picture-spacing" style="--ps:1.9rem;"></p>

---

<center markdown>

| Peripheral Name   | Interfaces with                     | Has events | Introduced in |
| ----------------- | ----------------------------------- | ---------- | ------------- |
| ender_cell        | Every Ender Cell block (all tiers)  | No         | N/A           |

</center>

---

## Functions

### getStoredEnergy
```
getStoredEnergy() -> number
```
Returns the quantity of stored energy inside the cell.

---

### getMaxEnergy
```
getMaxEnergy() -> number
```
Returns the maximum quantity of storable energy inside the cell.

---

### getChannel
```
getChannel() -> number
```
Returns the channel the Ender Cell is set to (0-indexed, starting at `0`).

---

### getMaxChannels
```
getMaxChannels() -> number
```
Returns the maximum number of channels of the Ender Cell set in the Powah config file.

---

### setChannel
```
setChannel(channel: number) -> nil
```
Sets the channel of the Ender Cell to `channel` (0-indexed, clamped to the valid range `0` to `11`).

---


## Changelog/Trivia

**1.19.2-0.X.XX.X**  
Added integration for Powah's Ender Cell
