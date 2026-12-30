# Energy Detector

> [!NOTE]
>
> **Picture**
>
> [![!Image of the Energy Detector block](<https://docs.advanced-peripherals.de/176/img/previews/energy_detector.apng>)](<https://docs.advanced-peripherals.de/176/img/previews/energy_detector.apng>)

The Energy Detector can detect energy flow and acts as a resistor. You can define the max flow rate to use it as a resistor.

> [!CAUTION]
>
> **Bug**
>
> The Energy Detector does not work on versions below 0.4.5b. It is recommended that you always use the latest version.

---

| Peripheral Name | Interfaces with | Has events | Introduced in | Minecraft version |
| --- | --- | --- | --- | --- |
| energyDetector | Forge Energy | No | 0.4.1b | Below 1.21.1 |
| energy\_detector | Forge Energy | No | \- | 1.21.1 and above |

---

## Functions

### getTransferRate

```text
getTransferRate() -> int
```

Returns the current energy that is going through the block.

```lua
local detector = peripheral.find("energyDetector")

-- prints "Current transfer rate: xxx FE/t"
-- where 'xxx' is the current energy flowing through the block
print("Current transfer rate: " .. detector.getTransferRate() .. " FE/t")
```

---

### getTransferRateLimit

```text
getTransferRateLimit() -> int
```

Returns the max rate limit of energy through the block which has been set using [`setTransferRateLimit`](<#settransferratelimit>).

---

### setTransferRateLimit

```text
setTransferRateLimit(limit: int) -> void
```

Set the max energy rate that will go through the block.

```lua
local detector = peripheral.find("energyDetector")

detector.setTransferRateLimit(512) -- Only 512 FE/t can go through the block
```

---

## Changelog/Trivia

The Energy Detector had some weird problems in versions before 0.4.6b The block was able to store infinite amounts of energy or it creates an limitless amount of energy.

**0.4.6b**  
The energy detector is now bug free. *hopefully*

**0.4.5b**  
Completely changed the system of the energy detector, but the energy detector was able to drain energy without any reason.

**0.4.3b**  
Created a crafting recipe for the detector.

**0.4.2b**  
The energy detector is now able to send energy automatically.

**0.4.1b**  
Added the lovely bugged energy detector.
