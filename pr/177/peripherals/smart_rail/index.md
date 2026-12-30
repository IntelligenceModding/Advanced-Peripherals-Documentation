# Smart Rail

> [!NOTE]
>
> **Picture**
>
> [![!Image of the Smart Rail](<https://docs.advanced-peripherals.de/177/img/previews/smart_rail.png>)](<https://docs.advanced-peripherals.de/177/img/previews/smart_rail.png>)

This rail is a combination of detector rail, activator rail, and powered rail.

---

| Peripheral Name | Interfaces with | Has events | Introduced in |
| --- | --- | --- | --- |
| smart\_rail | Minecarts | Yes | 0.8 |

---

## Events

### cart\_attached

Fires when a minecart get on a smart rail

**Values:**

1. `peripheral_name: string` The smart rail's name.
2. `carts_data: table` List of [Entity](<https://docs.advanced-peripherals.de/177/guides/lua_objects/index.md#entity>) object of the carts get on the rail in the tick.

```lua
local event, peripheral_name, carts_data = os.pullEvent("cart_attached")
print("Some carts is attached on " .. peripheral_name)
```

### cart\_detached

Fires when a minecart get off a smart rail

**Values:**

1. `peripheral_name: string` The smart rail's name.
2. `carts_id: table` List of UUID of the carts get off the rail in the tick.

```lua
local event, peripheral_name, carts_id = os.pullEvent("cart_detached")
print("Some carts is detached from " .. peripheral_name)
```

---

## Functions

### hasCarts

```text
hasCarts() -> boolean
```

Check if any carts is currently on the rail.

---

### getCarts

```text
getCarts() -> table
```

Returns the entity data of the carts currently on the rail.

---

### getState

```text
getState() -> string, number
```

Returns the current operate state of the rail.  
The default state is `"STOP", 0`

---

### setState

```text
setState(state: string | number) -> nil
```

Set the operate state of the rail.

Available states:

| State | ID | Description |
| --- | --- | --- |
| STOP | 0 | Stop any cart on the rail |
| PASS | 1 | Let any cart on the rail pass through like on a normal rail. |
| ACC\_NEG | 2 | Accelerate all carts on the rail towards negative axis direction (north and west). |
| ACC\_BOTH | 3 | Accelerate any cart passing the rail like on a powered rail. |
| ACC\_POS | 4 | Accelerate all carts on the rail towards positive axis direction (south and east). |

---

### isActivating

```text
isActivating() -> boolean
```

Check if the rail is acting like a powered activator rail.

---

### setActivating

```text
setActivating(value: boolean) -> nil
```

Set if the rail should act like a powered activator rail.

---

## Changelog/Trivia

**0.8**  
Added the Smart Rail peripheral.
