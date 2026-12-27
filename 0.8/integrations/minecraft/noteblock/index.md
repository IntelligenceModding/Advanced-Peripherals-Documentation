# Note Block

> [!NOTE]
>
> **Picture**
>
> [![!Image of the Noteblock block](<https://docs.advanced-peripherals.de/0.8/img/previews/noteblock.png>)](<https://docs.advanced-peripherals.de/0.8/img/previews/noteblock.png>)

A [Note Block](<https://minecraft.fandom.com/wiki/Note_Block>) is a musical block that emits sounds when punched or powered with redstone.

---

| Peripheral Name | Interfaces with | Has events | Introduced in |
| --- | --- | --- | --- |
| note\_block | Note Block | No | 0.7.4r |

---

## Functions

### playNote

```text
playNote() -> void
```

Plays the Note Block's current note sound.

---

### getNote

```text
getNote() -> number
```

Returns the index for the Note Block's current note. A number from 0 to 24.

---

### changeNoteBy

```text
changeNoteBy(note: number) -> number
```

Changes the Note Block's note to the given `note`. `note` must be a number from `0` to `24` (throws an error if out of range).  
Returns the new `note`.

---

### changeNote

```text
changeNote() -> number
```

Increments the Note Block's note to the next available note.  
Returns the new note if successful or -1 if not successful.

---

## Changelog/Trivia

**0.7.4r**  
Added the Note Block integration

**0.6b**  
Added integration for Minecraft
