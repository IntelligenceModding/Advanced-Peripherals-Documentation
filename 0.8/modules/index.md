# Modules

Modules are used in [Smart Glasses](<https://docs.advanced-peripherals.de/0.8/items/smart_glasses/index.md>).

You may access all modules via `smartglasses.modules` (or run the built-in `glasses_modules` shell program to list equipped modules). Alternatively, you can access the underlying `smart_glasses` peripheral via `peripheral.wrap('back')` (exposing `getModules()`, `hasModule(id)`, and `getModule(id)` — not recommended for normal scripts).

Built-in modules:

| Module | ID | Alias |
| --- | --- | --- |
| [Hotkey Module](<https://docs.advanced-peripherals.de/0.8/modules/hotkey/index.md>) | `advancedperipherals:hotkey` | `nil` |
| [Keyboard Module](<https://docs.advanced-peripherals.de/0.8/modules/keyboard/index.md>) | `advancedperipherals:keyboard` | `"keyboard"` |
| [Night Vision Module](<https://docs.advanced-peripherals.de/0.8/modules/night_vision/index.md>) | `advancedperipherals:night_vision` | `"nightVision"` |
| [Overlay Module](<https://docs.advanced-peripherals.de/0.8/modules/overlay/index.md>) | `advancedperipherals:overlay` | `"overlay"` |

List all modules:

```lua
for name, module in pairs(smartglasses.modules) do
    if name == module.getId() then
        print('Module ' .. name .. ' has alias ' .. tostring(module.getAlias()))
    end
end
```

Use specific module:

```lua
-- turn off night vision
if not smartglasses.modules['advancedperipherals:night_vision'] then
    error('Night vision module is not equipped')
end

smartglasses.modules['advancedperipherals:night_vision'].enableNightVision(false) -- use module ID
smartglasses.modules.nightVision.enableNightVision(false) -- use module alias name
```

> [!NOTE]
>
> It is recommended to locate a module by its full ID (e.g. `smartglasses.modules['advancedperipherals:overlay']`), instead of using its alias (e.g. `smartglasses.modules.overlay`), because aliases may silently conflict with other addons.  
> Aliases are best used during temporary testing and/or in the interactive Lua shell.

---

## Events

### glasses\_module

Fires when a glasses module is attached.

**Values:**

1. `id: string` The id of the module

```lua
local event, moduleId = os.pullEvent('glasses_module')
print('Module ' .. moduleId .. ' is attached')
```

### glasses\_module\_detach

Fires when a glasses module is detached.

**Values:**

1. `id: string` The id of the module

```lua
local event, moduleId = os.pullEvent('glasses_module_detach')
print('Module ' .. moduleId .. ' is detached')
```

---

## Functions

These functions exist on all modules.

### getId

```text
getId() -> string
```

Returns the module's ID.

### getAlias

```text
getAlias() -> string | nil
```

Returns the module's alias name, if have one.
