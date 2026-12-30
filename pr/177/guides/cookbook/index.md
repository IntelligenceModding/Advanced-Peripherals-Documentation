# Cookbook & Examples

Ready-to-use Lua snippets for **Advanced Peripherals 0.8**. Click any `(1)` annotation marker inside a code block for an explanation.

---

## Safe Peripheral Wrapper

Safely wrap a peripheral while handling both missing blocks and server-disabled peripherals.

```lua
local function requirePeripheral(peripheralType)
    local p = peripheral.find(peripheralType)
    if not p then
        error("No '" .. peripheralType .. "' peripheral attached", 0)
    end
    if p.peripheralDisabled then -- (1)!
        error("Peripheral '" .. peripheralType .. "' is disabled in server config", 0)
    end
    return p
end

local chat = requirePeripheral("chat_box")
```

1. Check existence of `peripheralDisabled` without calling it — it is only present when the peripheral is disabled in server config.

---

## ME / RS Bridge Auto-Stocker

Automatically keep a target list of items stocked in your Applied Energistics 2 or Refined Storage 2 network using the unified `storage_bridge` peripheral.

```lua
local bridge = peripheral.find("storage_bridge") -- (1)!
assert(bridge and not bridge.peripheralDisabled, "Attach an ME or RS Bridge")

local STOCK_TARGETS = {
    ["minecraft:glass"] = 256,
    ["minecraft:torch"] = 128,
}

while true do
    if bridge.isOnline() then
        for itemName, targetCount in pairs(STOCK_TARGETS) do
            local item = bridge.getItem({ name = itemName })
            local current = item and item.count or 0
            local missing = targetCount - current

            if missing > 0 and not bridge.isCrafting({ name = itemName }) then -- (2)!
                local job, err = bridge.craftItem({ name = itemName, count = missing })
                if job then
                    print(("Scheduled %dx %s"):format(missing, itemName))
                else
                    print(("Could not craft %s: %s"):format(itemName, tostring(err)))
                end
            end
        end
    end
    sleep(10)
end
```

1. `storage_bridge` matches both `me_bridge` and `rs_bridge` in 0.8.
2. Prevents queuing duplicate crafting jobs while a previous job for the same item is still running.

---

## Chat Box Command Handler

Listen for hidden `$` commands in chat and reply privately to the sender.

```lua
local chat = peripheral.find("chat_box")
assert(chat and not chat.peripheralDisabled, "Attach a Chat Box")

while true do
    local _, uuid, username, message, isHidden = os.pullEvent("chat")

    if isHidden and message == "ping" then -- (1)!
        chat.sendMessage("Pong!", {
            player = username, -- (2)!
            prefix = "Base",
            brackets = "[]",
            bracketsColor = "&b",
        })
    end
end
```

1. Messages starting with `$` (e.g., `$ping`) are hidden from global chat and set `isHidden = true` with the `$` stripped from `message`.
2. Specifying `player` sends the message only to that player instead of broadcasting globally.

---

## Smart Glasses 2D HUD Starter

Display a live clock on the wearer's HUD using the [Overlay Module](<https://docs.advanced-peripherals.de/177/modules/overlay/index.md>) without redraw flickering.

```lua
local overlay = smartglasses.modules.overlay -- (1)!
assert(overlay, "Install an Overlay Module in your Smart Glasses")

overlay.clear()

local label = overlay.createText({ -- (2)!
    gui = true,
    x = 10,
    y = 10,
    color = 0x55FFFF,
    content = "Loading...",
    shadow = true,
})

while true do
    local timeStr = textutils.formatTime(os.time(), true)
    label.setContent("Time: " .. timeStr) -- (3)!
    sleep(1)
end
```

1. Runs on a computer built into [Smart Glasses](<https://docs.advanced-peripherals.de/177/items/smart_glasses/index.md>) (or via [Smart Glasses Interface](<https://docs.advanced-peripherals.de/177/items/smart_glasses_interface/index.md>)).
2. `createText` returns a live handle to the HUD object; `gui = true` places it in 2D HUD space.
3. Updating an attribute mutates the object in place and syncs to the client automatically.

---

## Player Detector Welcome / Security Alert

React whenever a player enters or leaves a configured radius around a [Player Detector](<https://docs.advanced-peripherals.de/177/peripherals/player_detector/index.md>).

```lua
local detector = peripheral.find("player_detector")
local chat = peripheral.find("chat_box")
assert(detector and chat, "Attach a Player Detector and Chat Box")

local RADIUS = 16
local present = {}

while true do
    local nearby = {}
    for _, name in ipairs(detector.getPlayersInRange(RADIUS)) do
        nearby[name] = true
        if not present[name] then
            chat.sendMessage("Welcome, " .. name .. "!", { prefix = "Security", bracketsColor = "&a" })
        end
    end

    for name in pairs(present) do
        if not nearby[name] then
            print(name .. " left the area")
        end
    end

    present = nearby
    sleep(1)
end
```
