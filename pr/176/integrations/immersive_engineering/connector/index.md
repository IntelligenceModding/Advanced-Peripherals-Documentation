# Redstone Wire Connector

> [!CAUTION]
>
> **Only available in version 1.16**

> [!NOTE]
>
> **Picture**
>
> [![!Image of the Redstone Connector block](<https://docs.advanced-peripherals.de/176/img/previews/redstone_connector.png>)](<https://docs.advanced-peripherals.de/176/img/previews/redstone_connector.png>)

The Redstone Wire Connector is a block from Immersive Engineering to connect redstone wire over big distances.

> [!WARNING]
>
> **Requirement**
>
> Requires the [Immersive Engineering](<https://www.curseforge.com/minecraft/mc-mods/immersive-engineering>) mod to be installed

---

| Peripheral Name | Interfaces with | Has events | Introduced in |
| --- | --- | --- | --- |
| redstoneConnector | Redstone Wire Connector block | No | 0.6b |

---

## Functions

### getRedstoneChannel

```text
getRedstoneChannel() -> string
```

Returns the current redstone channel.

---

### setRedstoneChannel

```text
setRedstoneChannel(color: string) -> void
```

Sets the current redstone `color` channel for the connector.

---

### getRedstoneForChannel

```text
getRedstoneForChannel(color: string) -> number
```

Returns the redstone signal strength for the given `color` channel. A number from 0 to 15.

---

### getOutput

```text
getOutput() -> number
```

Returns the redstone signal stength for the current channel.

---

### isInputMode

```text
isInputMode() -> boolean
```

Returns true if the Redstone Wire Connector is being used as an input.

---

## Changelog/Trivia

**0.6b**  
Added integration for Immersive Engineering
