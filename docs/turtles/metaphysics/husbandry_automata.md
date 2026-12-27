---
comments: true
tags:
  - turtle-upgrade
  - automata
---

# Husbandry Automata

!!! picture inline end
    ![!Image of the Husbandry Automata Upgrade](../../img/previews/husbandry_automata.png){ align=right }

Husbandry automata is a turtle with a Husbandry Mechanic Soul upgrade. This upgrade has all of the abilities of a [Weak Automata](./weak_automata.md) (except `feedSoul`) plus some additional abilities:  
• Use items on animals  
• Get information about an animal  
• Scan for nearby animals  
• Capture and release animals  

<p class="picture-spacing" style="--ps:1.2rem;"></p>

---

<center markdown>

| Peripheral Name              | Interfaces with | Has events | Introduced in |
| ---------------------------- | --------------- | ---------- | ------------- |
| husbandry_automata, automata | World           | No         | 0.7r          |

</center>

---

## How to craft

To create a husbandry soul, you need to feed 3 different types of animals via the [feedSoul](weak_automata.md#feedsoul) function to a weak automata core.
The core needs to be placed inside the turtle into the current active slot(Usually the first one).

The turtle needs 9 animals in total:

| Animal  | Amount |
| ------- | ------ |
|   Cow   | 3      |
|  Sheep  | 3      |
| Chicken | 3      |

Step by Step:

- Create a weak automata turtle(A normal turtle with a weak automata core as upgrade)
- Place another weak automata core in the current active slot of the turtle
- run `weakAutomata#feedSoul()` for every animal while the animal is in front of the turtle

Example 
```lua
core = peripheral.find("weak_automata")

successful, message = core.feedSoul()
print(successful)
print(message)
```

---

## Functions

### useOnAnimal
```
useOnAnimal([options: table]) -> (boolean, string) | (nil, string)
```
Tries to use the currently selected item on the animal in front of the turtle.  
Returns `true` and the interaction result on success, `false` and the interaction result if not consumed, or `nil` and an error message if the operation fails.

#### `options` properties

| name  | type            | Description                                                                     | Default |
| ----- | --------------- | ------------------------------------------------------------------------------- | ------- |
| pitch | `number | nil`  | Relative pitch degrees, negative means to look up, positive means to look down  | `0`     |
| yaw   | `number | nil`  | Relative yaw degrees, negative means to turn left, positive means to turn right | `0`     |
| sneak | `boolean | nil` | Sneak while interacting                                                         | `false` |

---

### inspectAnimal
```
inspectAnimal([options: table]) -> table | nil, string
```
Returns information about the animal that is in front of the turtle or `nil` and an error message.

#### `options` properties

| name  | type           | Description                                                                     | Default |
| ----- | -------------- | ------------------------------------------------------------------------------- | ------- |
| pitch | `number | nil` | Relative pitch degrees, negative means to look up, positive means to look down  | `0`     |
| yaw   | `number | nil` | Relative yaw degrees, negative means to turn left, positive means to turn right | `0`     |

---

### searchAnimals
```
searchAnimals([detailed: boolean]) -> table
```
Returns a list of the animals around the turtle. If `detailed` is `true`, returns detailed entity information (defaults to `false`).

---

### captureAnimal
```
captureAnimal([options: table]) -> true | nil, string
```
If an animal is in front of the turtle that animal will be captured and stored in the turtle.  
Returns `true` if an animal is captured or `nil` and an error message.

#### `options` properties

| name  | type           | Description                                                                     | Default |
| ----- | -------------- | ------------------------------------------------------------------------------- | ------- |
| pitch | `number | nil` | Relative pitch degrees, negative means to look up, positive means to look down  | `0`     |
| yaw   | `number | nil` | Relative yaw degrees, negative means to turn left, positive means to turn right | `0`     |

---

### releaseAnimal
```
releaseAnimal() -> true | nil, string
```
Returns `true` if it releases the stored animal or `nil` and an error message.

---

### getCapturedAnimal
```
getCapturedAnimal([detailed: boolean]) -> table | nil, string
```
Returns a table of information about the stored animal or `nil` and an error message. If `detailed` is `true`, returns detailed entity information (defaults to `false`).

---

## Changelog/Trivia

**0.7r**  
Added the Husbandry Automata
