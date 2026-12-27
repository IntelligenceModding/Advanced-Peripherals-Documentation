# Turtles

Advanced Peripherals provides both standard turtle upgrades (bringing block peripherals onto turtles) and **Metaphysics Automata** upgrades that let turtles interact with the world, mobs, and portals.

## Standard Turtle Upgrades

| Turtle Upgrade | Peripheral ID(s) | Events | Introduced in |
| --- | --- | :---: | --- |
| [Chatty Turtle](chatty_turtle.md) | `chat_box` | :white_check_mark: | 0.1b |
| [Chunky Turtle](chunky_turtle.md) | `chunky` | — | 0.4b |
| [Compass Turtle](compass_turtle.md) | `compass` | — | 0.7.7r |
| [Environment Turtle](environment_turtle.md) | `environment_detector` | — | 0.1b |
| [Geoscanning Turtle](geo_scanner_turtle.md) | `geo_scanner` | — | 0.7r |
| [Player Turtle](player_turtle.md) | `player_detector` | :white_check_mark: | 0.1b |
| [Saddle Turtle](saddle_turtle.md) | `saddle` | :white_check_mark: | 0.8 |

## Metaphysics Automata

| Automata Upgrade | Peripheral ID(s) | Events | Key Abilities |
| --- | --- | :---: | --- |
| [Weak Automata](metaphysics/weak_automata.md) | `weak_automata`, `automata` | — | World interaction, using tools, sucking items, charging |
| [Husbandry Automata](metaphysics/husbandry_automata.md) | `husbandry_automata`, `automata` | — | Capturing/releasing animals, inspecting & interacting with mobs |
| [End Automata](metaphysics/end_automata.md) | `end_automata`, `automata` | :white_check_mark: | Saving warp points, teleporting, crossing portals |
| [Overpowered Automata](metaphysics/overpowered_automata.md) | `overpowered_*_automata`, `automata` | End only | Higher limits and lower cooldowns (can break if overused) |

!!! info
    Automata operations consume fuel and trigger cooldowns. See [Cooldowns and Fuel consumption](../guides/cooldowns_and_fuel_consumption.md) for how fuel consumption rates scale.
