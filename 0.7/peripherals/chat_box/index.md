# Chat Box

> [!NOTE]
>
> **Picture**
>
> [![!Image of the Chat Box block](<https://docs.advanced-peripherals.de/0.7/img/previews/chat_box.apng>)](<https://docs.advanced-peripherals.de/0.7/img/previews/chat_box.apng>)

The Chat Box is able to read and write messages to the in-game chat. You can send messages to just one player or to everyone.

> [!TIP]
>
> **Hint**
>
> If you prefix your message with a $ the message will not be sent to the global chat but it will still fire the chat event.  
> Example:  
> `$this message is hidden!`

---

| Peripheral Name | Interfaces with | Has events | Introduced in | Minecraft version |
| --- | --- | --- | --- | --- |
| chatBox | Game Chat | Yes | 0.1b | Below 1.21.1 |
| chat\_box | Game Chat | Yes | \- | 1.21.1 and above |

---

## Events

### chat

Fires when a player sends a message into the chat.  
**Values:**  
1\. `username: string` The username of the player who sent the message  
2\. `message: string` The message sent by the player  
3\. `uuid: string` The player's uuid  
4\. `isHidden: boolean` Whether the message is hidden or not  
5\. `messageUtf8: string` The message sent by the player, with utf characters.

```lua
local event, username, message, uuid, isHidden, messageUtf8 = os.pullEvent("chat")
print("The 'chat' event was fired with the username " .. username .. " and the message " .. message)
```

> [!NOTE]
>
> **Info**
>
> The `chat` event will fire when a chatbox has been connected to a computer. You don't have to `.wrap()` or `.find()` the peripheral (unless you intend to send messages).

---

## Functions

### sendMessage

```text
sendMessage(message: string[, prefix: string, brackets: string, bracketColor: string, range: number, utf8Support: boolean]) -> true | nil, string
```

Broadcasts a message to the global chat or if `range` is specified it is sent to all players in the range.  
The `prefix` will change the text that appears inside the brackets at the start of a message. Defaults to "AP".  
To change the `brackets` used around the prefix you must specify a string like so:  
`"[]"`, `"()"`, `"<>"`, ...  
`bracketColor` specifies the color to use for the brackets, this must be in the [MOTD code format](<https://www.digminecraft.com/lists/color_list_pc.php>).

If `utf8Support` is `true`: `message`, `prefix`, `brackets`, and `bracketColor` are all expected to be UTF8 encoded, using the `utf8` standard library, unicode escape sequences, or similar.

Returns true if the message is successfully sent, or nil and an error message if it fails.

```lua
local chatBox = peripheral.find("chatBox")

chatBox.sendMessage("Hello world!") -- Sends "[AP] Hello world!" in chat
os.sleep(1) -- We must account for the cooldown between messages, this is to prevent spam
chatBox.sendMessage("I am dave", "Dave") -- Sends "[Dave] I am dave"
os.sleep(1)
-- sends a smilely emoji to chat,
-- leaving all other parameters at their defaults.
chatBox.sendMessage("\u{1F600}", nil, nil, nil, nil, true)
os.sleep(1)

-- Sends message "Welcome!" with cyan <> brackets around "<Box>"
-- to players within 30 blocks of the chat box
chatBox.sendMessage("Welcome!", "Box", "<>", "&b", 30)
```

> [!TIP]
>
> Just like the `bracketColor` argument you can add colors to the `message` and `prefix` arguments using the same [MOTD color code format](<https://www.digminecraft.com/lists/color_list_pc.php>).  
> Since CC doesn't accept non-ascii charactor `§`, you should replace it with `&`.  
> If you want to send colored message but not only colored brackets, please use [`sendFormattedMessage()`](<#sendformattedmessage>) instead.

---

### sendMessageToPlayer

```text
sendMessageToPlayer(message: string, username: string[, prefix: string, brackets: string, bracketColor: string, range: number, utf8Support: boolean]) -> true | nil, string
```

Similar to [`sendMessage()`](<#sendmessage>) this sends a message to one specific player. Specify the player to send the message to with the `username` parameter.

```lua
local chatBox = peripheral.find("chatBox")

chatBox.sendMessageToPlayer("Hello there.", "Player123") -- Sends "[AP] Hello there." to Player123 in chat
```

### sendToastToPlayer

```text
sendToastToPlayer(message: string, title: string, username: string[, prefix: string, brackets: string, bracketColor: string, range: number, utf8Support: boolean]) -> true | nil, string
```

Sends a toast to the specified player. The design of the toast is the classic notification design. It's planned to add a custom rendered design in the future.

[![!Image of the toast](<https://docs.advanced-peripherals.de/0.7/img/chat_box/toast.png>)](<https://docs.advanced-peripherals.de/0.7/img/chat_box/toast.png>)

```lua
local chatBox = peripheral.find("chatBox")

chatBox.sendToastToPlayer("I will chat box you", "Hello", "Dev", "&4&lBoxi", "()", "&c&l")
```

---

### sendFormattedMessage

```text
sendFormattedMessage(json: string[, prefix: string, brackets: string, bracketColor: string, range: number, utf8Support: boolean]) -> true | nil, string
```

This function is fundamentally the same as [`sendMessage()`](<#sendmessage>) except it takes a json text component as the first parameter.  
Find out more information on how the text component format works on the [minecraft wiki](<https://minecraft.wiki/w/Text_component_format>). You can generate the json at [minecraft.tools](<https://minecraft.tools/en/json_text.php?json=Welcome to Minecraft Tools>).

```lua
local chatBox = peripheral.find("chatBox")

local message = {
    {text = "Click "}, 
    {
        text = "here",
        underlined = true,
        color = "aqua",
        clickEvent = {
            action = "open_url",
            value = "https://advancedperipherals.madefor.cc/"
        }
    },
    {text = " for the AP "},
    {text = "documentation", color = "red"},
    {text = "!"}
}

local json = textutils.serialiseJSON(message)

chatBox.sendFormattedMessage(json)
```

---

### sendFormattedMessageToPlayer

```text
sendFormattedMessageToPlayer(json: string, username: string[, prefix: string, brackets: string, bracketColor: string, range: number, utf8Support: boolean]) -> true | nil, string
```

Similar to [`sendFormattedMessage()`](<#sendformattedmessage>) this sends a formatted message to one specific player. Specify the player to send the message to with the `username` parameter.

---

### sendFormattedToastToPlayer

```text
sendFormattedToastToPlayer(messageJson: string, titleJson: string, username: string[, prefix: string, brackets: string, bracketColor: string, range: number, utf8Support: boolean]) -> true | nil, string
```

This function is fundamentally the same as [`sendToast()`](<#sendtoasttoplayer>) except it takes a json text component as the first and second parameter.  
Find out more information on how the text component format works on the [minecraft wiki](<https://minecraft.wiki/w/Text_component_format>). You can generate the json at [minecraft.tools](<https://minecraft.tools/en/json_text.php?json=Welcome to Minecraft Tools>).

[![!Image of the formatted toast](<https://docs.advanced-peripherals.de/0.7/img/chat_box/toast_formatted.png>)](<https://docs.advanced-peripherals.de/0.7/img/chat_box/toast_formatted.png>)

```lua
local chatBox = peripheral.find("chatBox")


local title = {
    { text = "Hello", color = "dark_purple"}
}

local message = {
    { text = "I will chat "},
    { text = "box ", color = "red"},
    { text = "you"}
}

local titleJson = textutils.serializeJSON(title)
local messageJson = textutils.serialiseJSON(message)

successful, error = chatBox.sendFormattedToastToPlayer(messageJson, titleJson, "Dev", "&4&lBoxi", "()", "&c&l")
```

---

## Changelog/Trivia

**TODO when merged?** Added UTF-8 support, allowing sending/recieving any unicode character supported by minecraft.

**1.19.2-0.7.33r/1.20.1-0.7.37r**  
Added `sendToastToPlayer` and `sendFormattedToastToPlayer`

**0.7r**  
Added the `uuid` and `isHidden` parameter to the **chat** event. Also added the `sendFormattedMessage` function.

**4.0b**  
Fixed the chat box so that is should now work in LAN worlds

**0.1b**  
Added the chat box. This was the first feature of the mod.
