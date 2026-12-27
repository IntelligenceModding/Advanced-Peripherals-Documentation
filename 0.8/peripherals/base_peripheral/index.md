# Base Peripheral

All peripherals in AdvancedPeripherals contains these basic methods defined below.

---

## Functions

### getName

```text
getName() -> string | nil
```

Returns the custom name of the peripheral, or `nil` if none is set.

---

### setName

```text
setName(name: string) -> nil
```

Sets the custom name of the peripheral.

---

### getConfiguration

```text
getConfiguration() -> table
```

Returns the configuration of the peripheral.

Configuration table is in the following format:

```text
{
    [<configuration name>]: any = <configuration value>
    operations: table | nil = {
        [<operation name>]: table = {
            name: string = <operation name>
            type: string = <operation type>
            [<addition fields>] = <addition values>
            getCost(args...) -> number
            getCooldown() -> number
        }
    }
}
```

> [!NOTE]
>
> `operations` field only exists if any operation presents on the peripheral.

---

### peripheralDisabled

```text
peripheralDisabled() -> true
```

See [Disabled Peripherals](<https://docs.advanced-peripherals.de/0.8/guides/disabled_peripherals/index.md>) for more information.

> [!NOTE]
>
> `peripheralDisabled` method only exists when the peripheral is disabled by server config, and it will always return `true`.

---

## Changelog/Trivia

**0.8**  
`getOperationCooldown` is replaced by `getCooldown` method returned in `getConfiguration`.
