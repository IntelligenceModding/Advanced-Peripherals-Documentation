# Turtles: Cooldowns and Fuel consumption

For information on the different types of cooldowns and operations that a turtle may have see the Automatas:

- [Weak Automata](<https://docs.advanced-peripherals.de/176/turtles/metaphysics/weak_automata/index.md>)
- [Husbandry Automata](<https://docs.advanced-peripherals.de/176/turtles/metaphysics/husbandry_automata/index.md>)
- [End Automata](<https://docs.advanced-peripherals.de/176/turtles/metaphysics/end_automata/index.md>)
- [Overpowered Automata](<https://docs.advanced-peripherals.de/176/turtles/metaphysics/overpowered_automata/index.md>)

---

All world changing operations will consume turtle fuel (unless it is disabled in the CC:Tweaked configuration). Most of these operations have cooldowns, so you should consider this in your code. Hopefully, every active cooldown can be retrieved via peripheral methods.

## Consumption vs Cooldowns

Higher fuel consumption rate will reduce operation cooldowns, but obviously will increase the consumption of fuel. For example, if a click operation required 1 fuel point to perform and has a 5 second cooldown; with a fuel consumption rate of 2 you can perform a click operation every 2.5 seconds, but at the cost of 2 fuel points.

## Maximum fuel consumption

However, fuel consumption rate is not so simple! Every mechanic soul has a max fuel consumption limitation, that can be retrieved via the [`getConfiguration()`](<https://docs.advanced-peripherals.de/176/turtles/metaphysics/weak_automata/index.md#getconfiguration>) method.

## Fuel point usage

Also, the fuel cost multiplier grows exponentially as you increase the fuel consumption rate `f`. A rate of `1` has multiplier `1`, rate `2` has multiplier `2`, rate `3` has multiplier `4`, rate `4` has multiplier `8`, rate `5` has multiplier `16`, etc.

\\\[ \\operatorname{cost} C = \\operatorname{baseCost} \\times 2^{f - 1} \\\]
