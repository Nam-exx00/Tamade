# The Tamade Instruction Set Standard Module Instruction Layout

> All sections are 32-bit little-endian.

| Section | Location |
|-|-|
| `opc` | `[127:096]` |
| `dst` | `[095:064]` |
| `lft` | `[063:032]` |
| `rgt` | `[031:000]` |