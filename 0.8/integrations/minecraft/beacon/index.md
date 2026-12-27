# Beacon

> [!NOTE]
>
> **Picture**
>
> [![!Image of the Beacon block](<https://docs.advanced-peripherals.de/0.8/img/previews/beacon.png>)](<https://docs.advanced-peripherals.de/0.8/img/previews/beacon.png>)

A [Beacon](<https://minecraft.fandom.com/wiki/Beacon>) is a block that projects a light beam skyward and can provide status effects such as Speed, Jump Boost, Haste, Regeneration, Resistance, or Strength to nearby players.

---

| Peripheral Name | Interfaces with | Has events | Introduced in |
| --- | --- | --- | --- |
| beacon | Beacon block | No | 0.6b |

---

## Functions

### getLevel

```text
getLevel() -> number
```

Returns the level of the Beacon.

---

### getPrimaryEffect

```text
getPrimaryEffect() -> string
```

Returns the registry name of the beacon's primary effect, or `"none"` if none is active.

---

### getSecondaryEffect

```text
getSecondaryEffect() -> string
```

Returns the registry name of the beacon's secondary effect, or `"none"` if none is active.

---

## Changelog/Trivia

**0.6b**  
Added integration for Minecraft
