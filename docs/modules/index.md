---
comments: true
---

# Modules

Modules are used in [Smart Glasses](../items/smart_glasses.md).

You may access all modules via `smartglasses.modules` (or run the built-in `glasses_modules` shell program to list equipped modules).
Alternatively, you can access the underlying `smart_glasses` peripheral via `peripheral.wrap('back')` (exposing `getModules()`, `hasModule(id)`, and `getModule(id)` — not recommended for normal scripts).

Built-in modules:

| Module | ID | Alias |
| ------ | -- | ----- |
| [Hotkey Module](./hotkey.md) | `advancedperipherals:hotkey` | `nil` |
| [Keyboard Module](./keyboard.md) | `advancedperipherals:keyboard` | `"keyboard"` |
| [Night Vision Module](./night_vision.md) | `advancedperipherals:night_vision` | `"nightVision"` |
| [Overlay Module](./overlay.md) | `advancedperipherals:overlay` | `"overlay"` |

List all modules:
```lua linenums="1"
for name, module in pairs(smartglasses.modules) do
	if name == module.getId() then
		print('Module ' .. name .. ' has alias ' .. tostring(module.getAlias()))
	end
end
```

Use specific module:
```lua linenums="1"
-- turn off night vision
if not smartglasses.modules['advancedperipherals:night_vision'] then
	error('Night vision module is not equipped')
end

smartglasses.modules['advancedperipherals:night_vision'].enableNightVision(false) -- use module ID
smartglasses.modules.nightVision.enableNightVision(false) -- use module alias name
```

!!! note
    It is recommended to locate a module by its full ID (e.g. `smartglasses.modules['advancedperipherals:overlay']`),
    instead of using its alias (e.g. `smartglasses.modules.overlay`), because aliases may silently conflict with other addons.  
    Aliases are best used during temporary testing and/or in the interactive Lua shell.

---

## Events

### glasses_module

Fires when a glasses module is attached.

**Values:**

1. `id: string` The id of the module

```lua linenums="1"
local event, moduleId = os.pullEvent('glasses_module')
print('Module ' .. moduleId .. ' is attached')
```

### glasses_module_detach

Fires when a glasses module is detached.

**Values:**

1. `id: string` The id of the module

```lua linenums="1"
local event, moduleId = os.pullEvent('glasses_module_detach')
print('Module ' .. moduleId .. ' is detached')
```

---

## Functions

These functions exist on all modules.

### getId
```
getId() -> string
```

Returns the module's ID.

### getAlias
```
getAlias() -> string | nil
```

Returns the module's alias name, if have one.
