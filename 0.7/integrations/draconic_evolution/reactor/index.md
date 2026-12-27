#### [Go Back](<https://docs.advanced-peripherals.de/0.7/integrations/index.md>)

# Draconic Reactor

> [!CAUTION]
>
> **Only available in versions =\>1.16-0.7.4r, \<1.16-0.7.7r**

> [!NOTE]
>
> **Picture**
>
> Image of the Reactor Stabilizer block

The Draconic Reactor is a powerful reactor used to create a massive amount of energy.

> [!WARNING]
>
> **Requirement**
>
> Requires the [Draconic Evolution](<https://www.curseforge.com/minecraft/mc-mods/draconic-evolution>) mod to be installed

## Functions

### getReactorInfo

```text
getReactorInfo() -> table
```

Returns a table with information about the reactor.

---

### chargeReactor

```text
chargeReactor() -> boolean
```

This initiates a disabled reactor and beings the reactor charging.  
Returns true if the reactor successfully begins charging.

---

### activateReactor

```text
activateReactor() -> boolean
```

Turns on the reactor and will being producing energy.  
Returns true if the reactor successfully activates.

---

### stopReactor

```text
stopReactor() -> boolean
```

Turns off the reactor.  
Returns true if the reactor successfully deactivates.

---

### setFailSafe

```text
setFailSafe(enabled: boolean) -> void
```

Enables and disables the reactor's fail safe.

---

## Changelog/Trivia

**0.7.4r**  
Added Draconic Evolution integration
