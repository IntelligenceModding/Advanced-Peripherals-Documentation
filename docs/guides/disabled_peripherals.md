---
comments: true
---

# Disabled Peripherals

Peripherals can be disabled in the server configuration file of AP at `{world_folder}/serverconfig/Advancedperipherals/peripherals.toml` (or `{minecraft_folder}/defaultconfigs/Advancedperipherals/peripherals.toml` for new worlds; automata cores are configured in `metaphysics.toml` in the same folder).

When disabled, these peripherals can still be wrapped but all the functions throw a LuaException. Besides that, you can now find a new function called `peripheralDisabled`.
You can simply check in your script if a connected peripheral is disabled via the following example.

```lua linenums="1"
box = peripheral.find("chat_box") -- (1)
if box.peripheralDisabled then -- (2)
  error("Peripheral is Disabled", 0)
end
print("Peripheral is not Disabled")
```

1.  Can be any peripheral, as long as it is from AP.
2.  We just check if the function exists, we don't run it since the function does not exist when the peripheral is not disabled.
