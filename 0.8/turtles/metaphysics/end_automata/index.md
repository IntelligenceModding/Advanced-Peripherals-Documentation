# End Automata

> [!NOTE]
>
> **Picture**
>
> [![!Image of the End Automata Upgrade](<https://docs.advanced-peripherals.de/0.8/img/previews/end_automata.png>)](<https://docs.advanced-peripherals.de/0.8/img/previews/end_automata.png>)

End automata is a turtle with an End Mechanic Soul upgrade. This upgrade has all of the abilities of a [Weak Automata](<https://docs.advanced-peripherals.de/0.8/turtles/metaphysics/weak_automata/index.md>) (except `feedSoul`) plus its own additional abilities:  
• Teleport between saved locations  
• Save a location as a warp point

---

| Peripheral Name | Interfaces with | Has events | Introduced in |
| --- | --- | --- | --- |
| end\_automata, automata | World | Yes | 0.7r |

---

## How to craft

To create an end soul, you need to feed 10 endermans via the [feedSoul](<https://docs.advanced-peripherals.de/0.8/turtles/metaphysics/weak_automata/index.md#feedsoul>) function to a weak automata core. The core needs to be placed inside the turtle into the current active slot(Usually the first one).

The turtle needs 10 endermans in total:

| Mob | Amount |
| --- | --- |
| Enderman | 10 |

Step by Step:

- Create a weak automata turtle(A normal turtle with a weak automata core as upgrade)
- Place another weak automata core in the current active slot of the turtle
- run `weakAutomata#feedSoul()` for every enderman while the enderman is in front of the turtle

Example

```lua
core = peripheral.find("weak_automata")

successful, message = core.feedSoul()
print(successful)
print(message)
```

---

## Functions

### listPoints

```text
listPoints() -> table
```

Returns a list of all saved point names.

---

### savePoint

```text
savePoint(name: string) -> true | nil, string
```

This saves the turtle's current location as a warp point with the given `name` which can be teleported to at a future point in time.  
Returns true if the location is successfully saved, or nil and an error message.

---

### deletePoint

```text
deletePoint(name: string) -> true | nil, string
```

Delete a saved warp point with the given `name`.  
Returns true if the warp point exists and is successfully removed, or nil and an error message.

---

### distanceToPoint

```text
distanceToPoint(name: string) -> number | nil, string
```

Returns the distance from the turtle's current location to the location of the point using the [Manhattan distance formula](<https://en.wikipedia.org/wiki/Taxicab_geometry>). If the operation fails or the point does not exist then nil and an error message will be returned.

---

### estimateWarpCost

```text
estimateWarpCost(name: string) -> number | nil, string
```

Returns the fuel point cost to warp from the current location to the point with the given `name`. Or nil and an error message.

---

### warpToPoint

```text
warpToPoint(name: string) -> true | nil, string
```

Teleports the turtle from the current location to the location of the point with the given `name`.  
Returns true if the turtle is successfully teleported or nil and an error message.

---

### preparePortalWarp

```text
preparePortalWarp(direction: string | nil) -> table | nil, string
```

Prepare to cross a portal.  
Direction includes `up`, `top`, `down`, `bottom`, and `front` (default).  
If a portal is detected, a table with target dimension's information will be returns. Or nil and an error message.

| Field | Type | Description |
| --- | --- | --- |
| `name` | `string` | Target dimension's ID |
| `pos` | `table` | Position after teleport (`{ x, y, z }`) |
| `facing` | `string` | Facing direction after teleport |
| `costs` | `number` | Costs to active teleport |
| `canSpawn` | `boolean` | `true` if the destination is not blocked so turtle can perform the teleport, `false` otherwise. |
| `warpId` | `string` | The teleport id, uses in `activePortalWarp` |

---

### activePortalWarp

```text
activePortalWarp(warpId: string) -> true | nil, string
```

Active a portal and teleport through it.  
Can only be invoked in a short period after `preparePortalWarp` returns the `warpId`.

---

## Events

### portal\_prepare

Fires when a turtle detects a portal to cross during `preparePortalWarp`.

**Values:**

1. `data: table` Target portal information (same table returned by `preparePortalWarp`).

---

### portal\_prepare\_failed

Fires when a turtle fails to find or prepare a portal to cross during `preparePortalWarp`.

**Values:**

1. `warpId: string` The transport ID.
2. `error: string` The error message.

---

## Changelog/Trivia

**0.8** Added cross portal ability to end automata.

**0.7r**  
Added the End Automata
