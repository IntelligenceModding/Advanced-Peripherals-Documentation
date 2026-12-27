# Keyboard Module

> [!NOTE]
>
> **Picture**
>
> [![!Image of the Keyboard item](<https://docs.advanced-peripherals.de/0.8/img/previews/keyboard.png>)](<https://docs.advanced-peripherals.de/0.8/img/previews/keyboard.png>)

The Keyboard Module can listen to the same hotkey as [the Hotkey module](<https://docs.advanced-peripherals.de/0.8/modules/hotkey/index.md>) that players bind in their client.  
When active, the Keyboard Module forwards the player's `key`, `key_up`, `char`, and `paste` events to Smart Glasses.  
In addition, the Keyboard Module can capture the player's mouse by invoking `setCaptureMouse(true)`, and fire corresponding mouse events.  
Outside Smart Glasses, the Keyboard item can also be linked to a ComputerCraft computer block (Shift + Right-Click) and used as a remote keyboard.

| Module ID | Alias |
| --- | --- |
| `advancedperipherals:keyboard` | `"keyboard"` |

---

## Events

### keyboard\_open

Fires when the player opened the keyboard.

**Values:** *None*

```lua
os.pullEvent("keyboard_open")
print('Keyboard opened!')
```

---

### keyboard\_close

Fires when the player closed the keyboard.

**Values:** *None*

```lua
os.pullEvent("keyboard_close")
print('Keyboard closed!')
```

---

### player\_interaction

Fires during normal gameplay when the player performs an intercepted attack, use, or pick action.  
Interactions must be registered by [`setHandlingInteraction`](<#sethandlinginteraction>) first.

**Values:**

1. `interaction: number` Performing interaction: `1` for attack; `2` for use; `3` for pick.
2. `block_state: table | nil` Aiming [block](<https://docs.advanced-peripherals.de/0.8/guides/lua_objects/index.md#block-state>) (with additional `x`, `y`, `z`, and `face` fields), if targeting a block.
3. `entity_uuid: string | nil` Aiming entity UUID, if targeting an entity.

```lua
local event, interaction = os.pullEvent("player_interaction")
print('Interaction ' .. interaction .. ' is performed!')
```

---

### player\_mouse\_click

Fires when a player pressed a mouse button while keyboard module is capturing mouse.

**Values:**

1. `button: number` The mouse button which clicked down.

```lua
local event, button = os.pullEvent("player_mouse_click")
print('Mouse button ' .. button .. ' pressed!')
```

---

### player\_mouse\_up

Fires when the player released a mouse button while keyboard module is capturing mouse.

**Values:**

1. `button: number` The mouse button which released up.

```lua
local event, button = os.pullEvent("player_mouse_up")
print('Mouse button ' .. button .. ' released!')
```

---

### player\_mouse\_move

Fires when a player moved mouse while keyboard module is capturing mouse.

**Values:**

1. `dx: number` Horizontal mouse movement
2. `dy: number` Vertical mouse movement

```lua
local event, dx, dy = os.pullEvent("player_mouse_move")
print('Mouse moving: dy=' .. dy .. ' dx=' .. dx)
```

---

### player\_mouse\_scroll

Fires when a player scrolled mouse while keyboard module is capturing mouse.

**Values:**

1. `dy: number` Vertical mouse scroll amount
2. `dx: number` Horizontal mouse scroll amount

```lua
local event, dy, dx = os.pullEvent("player_mouse_scroll")
print('Mouse scrolling: dy=' .. dy .. ' dx=' .. dx)
```

---

## Functions

### isCapturingKeys

```text
isCapturingKeys() -> boolean
```

returns `true` if the keyboard is currently open, `false` otherwise.

---

### isCapturingMouse

```text
isCapturingMouse() -> boolean
```

returns `true` if the mouse is currently captured, `false` otherwise.

---

### setCaptureMouse

```text
setCaptureMouse(enable: boolean) -> nil
```

set if the mouse should be captured.

---

### isHandlingInteraction

```text
isHandlingInteraction(interaction: number) -> boolean
```

returns `true` if the interaction is currently being intercepted, `false` otherwise.

---

### setHandlingInteraction

```text
setHandlingInteraction(interaction: number, value: boolean) -> nil
```

set if the interaction should be intercepted.  
Intercepted interaction will not perform its normal duty, [`player_interaction`](<#player_interaction>) event will be fired instead.

| interaction | description |
| --- | --- |
| 1 | attack / dig block |
| 2 | use stuffs |
| 3 | pick block / entity |

---

## Changelog/Trivia

**0.8**  
Added Keyboard Module
