---
comments: true
tags:
  - integration
  - create
  - 0.8-new
---

# Blocks with Filter Behaviours

This integration works for all blocks with any type of filter behaviour. Like Basin and Brass Funnel.

---

<center markdown>

| Peripheral Name     | Interfaces with         | Has events | Introduced in |
| ------------------- | ----------------------- | ---------- | ------------- |
| filtering_behaviour | Filter Behaviour blocks | No         | 0.8           |

</center>

---

## Functions

### getFilter
```
getFilter() -> table | nil
```
Returns the current filter of the block, or `nil` if empty.

The returned table contains `count: number`, `upTo: boolean`, `type: string`, and type-specific fields:

- `type = "item"` (or `"unknown"`): `item` ([Item Stack](../../guides/lua_objects.md#item-stack) without `count`)
- `type = "list"`: `blacklist: boolean`, `ignoreNBT: boolean`, `filters: table` (list of nested filter tables)
- `type = "attribute"`: `mode: string`, `attributes: table` (list of attribute entries, each with `inverted: boolean`)
- `type = "package"`: `address: string`

---

### setFilter
```
setFilter([value: table]) -> true | (false, string)
```
Sets the filter to the given `value` (same structure as returned by `getFilter`), or clears the filter when omitted/`nil`.  
Returns `true` on success, or `false` and an error message on failure.

---

## Changelog/Trivia

**0.8**  
Added filter behaviour generic peripheral
