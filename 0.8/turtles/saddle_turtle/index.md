# Saddle Turtle

> [!NOTE]
>
> **Picture**
>
> [![!Image of the Saddle Turtle](<https://docs.advanced-peripherals.de/0.8/img/previews/saddle_turtle.png>)](<https://docs.advanced-peripherals.de/0.8/img/previews/saddle_turtle.png>)

The Saddle Turtle allow you to capture an entity or a player on to the turtle.

---

| Peripheral Name | Interfaces with | Has events | Introduced in |
| --- | --- | --- | --- |
| saddle | Entities | Yes | 0.8 |

---

## Events

### saddle\_capture

Fires when a turtle captures a creature on its saddle.

---

### saddle\_release

Fires when a turtle releases a creature from its saddle (or when the rider dismounts).

---

### saddle\_control

Fires when a player pressed/released movement key while riding on a saddle turtle.

**Values:**

1. `direction: string` The direction of player's movement key.
2. `pressed: boolean` `true` if the player pressed down the movement key, or `false` if it is released.

```lua
local event, direction, pressed = os.pullEvent('saddle_control')
print('Player ' .. (pressed and 'pressed' or 'released') .. ' key ' .. direction)
```

---

## Functions

---

### capture

```text
capture() -> true | (nil, string)
```

Capture an entity / player in front of the turtle.

---

### release

```text
release() -> true | (nil, string)
```

Release the current rider from the turtle.

---

### hasRider

```text
hasRider() -> boolean
```

Check if the turtle has a rider.

---

### getRider

```text
getRider([detailed: boolean]) -> table | (nil, string)
```

Get the rider's information. If `detailed` is `true`, returns detailed entity information (defaults to `false`).

---

## Changelog/Trivia

**0.8**  
Added the Saddle Turtle
