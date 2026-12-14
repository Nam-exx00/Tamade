# The Tamade Instruction Set Standard Module Slot Models

| Slot | Address | Width (Unit: Bit) | Binding | Initialize Value |
|-|-|-|-|
| `nul` | `0x00000000` | `1`  | Constant `0` | `0` |
| `p`   | `0x00000001` | `32` | Program Pointer (Point Instruction Start Address) | At Least 0x00000003 |
| `en`  | `0x00000002` | `1`  | System Switch (0 = Disable; 1 = Enable) |