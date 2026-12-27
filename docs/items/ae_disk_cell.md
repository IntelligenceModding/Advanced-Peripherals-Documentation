---
comments: true
---

# AE Disk Cell

!!! picture inline end
    ![!Image of AE Disk Cell items](../img/previews/ae_disk_cell.png){ align=right }

AE Disk Cells can be placed into an ME Drive or ME Chest to provide ComputerCraft disk storage through an [ME Bridge](../peripherals/base_storage_bridge.md).

Available tiers (decimal MB capacity, idle power drain `8 * MB` AE/t):

| Tier | Capacity | Idle Drain |
| ---- | -------- | ---------- |
| 1M   | 1 MB     | 8 AE/t     |
| 4M   | 4 MB     | 32 AE/t    |
| 16M  | 16 MB    | 128 AE/t   |
| 64M  | 64 MB    | 512 AE/t   |
| 256M | 256 MB   | 2048 AE/t  |

When inserted into a drive on the ME network, the ME Bridge exposes them as mounted disks (via its additional `"multi_drive"` peripheral type, `getMountPaths()`, and `disk` / `disk_eject` events).

---

## Changelog/Trivia

**0.8**  
Added AE Disk Cell
