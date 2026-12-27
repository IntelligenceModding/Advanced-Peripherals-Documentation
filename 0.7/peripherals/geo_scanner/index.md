# Geo Scanner

> [!NOTE]
>
> **Picture**
>
> [![!Image of the Geo Scanner block](<https://docs.advanced-peripherals.de/0.7/img/previews/geo_scanner.apng>)](<https://docs.advanced-peripherals.de/0.7/img/previews/geo_scanner.apng>)

The Geo Scanner provides information about blocks around it and the chunk of that it is in.

The Geo scanner has a delay between scans, so you must wait until you can scan again.

---

| Peripheral Name | Interfaces with | Has events | Introduced in | Minecraft version |
| --- | --- | --- | --- | --- |
| geoScanner | Blocks | No | 0.7r | Below 1.21.1 |
| geo\_scanner | Blocks | No | \- | 1.21.1 and above |

---

## Functions

### getMaxFuelLevel

```text
getMaxFuelLevel() -> number
```

Returns the maximum amount of possible stored fuel.

---

### cost

```text
cost(radius: number) -> number
```

Returns the cost in FE for a scan with the given `radius`.

---

### scan

```text
scan(radius: number) -> table | nil, string
```

Returns a list of data about all blocks in the radius. Or if the scan fails it returns nil and an error message.

#### Block Properties

| block | Description |
| --- | --- |
| name: `string` | The registry name of the block |
| tags: `table` | A list of block tags |
| x: `number` | The block's x coordinate |
| y: `number` | The block's y coordinate |
| z: `number` | The block's z coordinate |

---

### chunkAnalyze

```text
chunkAnalyze() -> table | nil, reason
```

Returns a table of data about how many of each ore type is in the block's chunk. Or if the analyze fails it returns nil and an error message.

---

## Changelog/Trivia

**0.7r**  
Added Geo Scanner peripheral.
