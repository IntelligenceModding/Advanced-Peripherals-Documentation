# Distance Detector

> [!NOTE]
>
> **Picture**
>
> [![!Image of the Distance Detector block](<https://docs.advanced-peripherals.de/176/img/previews/distance_detector.apng>)](<https://docs.advanced-peripherals.de/176/img/previews/distance_detector.apng>)

The Distance Detector can measure the distance between the peripheral and a object.

---

| Peripheral Name | Interfaces with | Has events | Introduced in |
| --- | --- | --- | --- |
| distance\_detector | Block / Entity | No | 0.8 |

---

## Functions

### getLaserVisibility

```text
getLaserVisibility() -> boolean
```

Returns if the laser is currently visible by players.

---

### setLaserVisibility

```text
setLaserVisibility(value: boolean) -> nil
```

Sets if the laser should be visible by players.

---

### getIgnoreTransparent

```text
getIgnoreTransparent() -> boolean
```

Returns if the laser is currently ignoring transparent blocks, such as glasses.

---

### setIgnoreTransparency

```text
setIgnoreTransparency(value: boolean) -> nil
```

Sets if the laser should ignore transparent blocks.

---

### detectingEntities

```text
detectingEntities() -> boolean
```

Returns if the laser is detecting entities.

---

### detectingBlocks

```text
detectingBlocks() -> boolean
```

Returns if the laser is detecting blocks.

---

### getDetectionMode

```text
getDetectionMode() -> string, number
```

Returns if the laser's detection mode.  
First value is string code `BLOCK`, `ENTITY`, or `BOTH`.  
Second value is corresponding number code 0, 1, or 2.

---

### setDetectionMode

```text
setDetectionMode(value: string | number) -> nil
```

Sets the laser's detection mode, `value` may be either string code or number code.

---

### getDistance

```text
getDistance() -> number
```

Returns the last distance between the peripheral and the first obstructing object. `-1` if nothing is detected within the max range.

---

### calculateDistance

```text
calculateDistance() -> number
```

Calculates and returns the current distance between the peripheral and the first obstructing object.

---

### getCalculatePeriodically

```text
getCalculatePeriodically() -> boolean
```

Returns if the laser will automatically recheck distance.

---

### setCalculatePeriodically

```text
setCalculatePeriodically(value: boolean) -> nil
```

Sets if the laser should automatically recheck distance.

---

### getMaxRange

```text
getMaxRange() -> number
```

Returns the max distance the laser will try to detect.

---

### setMaxRange

```text
setMaxRange(range: number) -> nil
```

Sets the max distance the laser should try to detect.

---

## Changelog/Trivia

**0.8**  
Added distance detector
