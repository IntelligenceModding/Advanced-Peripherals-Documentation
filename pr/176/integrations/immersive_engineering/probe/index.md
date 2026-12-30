# Redstone Probe

> [!CAUTION]
>
> **Only available in version 1.16**

> [!NOTE]
>
> **Picture**
>
> [![!Image of the Redstone Probe block](<https://docs.advanced-peripherals.de/176/img/previews/redstone_probe.png>)](<https://docs.advanced-peripherals.de/176/img/previews/redstone_probe.png>)

The Redstone Probe is a block from Immersive Engineering used to read and write data to a specific redstone channel.

> [!WARNING]
>
> **Requirement**
>
> Requires the [Immersive Engineering](<https://www.curseforge.com/minecraft/mc-mods/immersive-engineering>) mod to be installed

---

| Peripheral Name | Interfaces with | Has events | Introduced in |
| --- | --- | --- | --- |
| redstoneProbe | Redstone Probe block | No | 0.6b |

---

## Functions

### getSendingChannel

```text
getSendingChannel() -> string
```

Returns the current sending channel for the probe.

---

### setSendingChannel

```text
setSendingChannel(color: string) -> void
```

Sets the sending channel for the probe to the given `color` channel.

---

### getReceivingChannel

```text
getReceivingChannel() -> string
```

Returns the current receiving channel for the probe.

---

### setReceivingChannel

```text
setReceivingChannel(color: string) -> void
```

Sets the receiving channel for the probe to the given `color` channel.

---

### getRedstoneForChannel

```text
getRedstoneForChannel(color: string) -> number
```

Returns the redstone signal strength for the given `color` channel. A number from 0 to 15.

---

## Changelog/Trivia

**0.6b**  
Added integration for Immersive Engineering
