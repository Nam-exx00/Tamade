# The Tamade Instruction Set Standard Module Instruction Table

## Content

1. Basic Arithmetic
2. Bitwise Arithmetic
3. Shift
4. Compare
5. Control
6. Information
7. System

## Basic Arithmetic

| Opcode | Hexadecimal | Action |
|-|-|-|
| `add` | `0x00000000` | Add with `lft` and `rgt` into `dst`. |
| `sub` | `0x00000001` | Subtract with `lft` and `rgt` into `dst`. |

## Bitwise Arithmetic

| Opcode | Hexadecimal | Action |
|-|-|-|
| `and` | `0x00000002` | Perform an AND operation with `lft` and `rgt` into `dst`. |
| `or` | `0x00000003` | Perform an OR operation with `lft` and `rgt` into `dst`. |
| `eor` | `0x00000004` | Perform an Exclusive OR operation with `lft` and `rgt` into `dst`. |

## Shift

| Opcode | Hexadecimal | Action |
|-|-|-|
| `ls` | `0x00000005` | Treat `lft` as the shift amount and perform a logical left shift with `rgt` into `dst`. |
| `rs` | `0x00000006` | Treat `lft` as the shift amount and perform a logical right shift with `rgt` into `dst`. |
| `as` | `0x00000007` | Treat `lft` as the shift amount and perform an arithmetic right shift with `rgt` into `dst`. |

## Compare

| Opcode | Hexadecimal | Action |
|-|-|-|
| `ne` | `0x00000008` | If `lft` is not equal `rgt`, set `dst` to `1`, else set `dst` to `0`.  |
| `lt` | `0x00000009` | If `lft` is less than `rgt`, set `dst` to `1`, else set `dst` to `0`.  |
| `ilt` | `0x0000000A` | If `lft` as signed is less than `rgt` as signed, set `dst` to `1`, else set `dst` to `0`.  |

## Control

| Opcode | Hexadecimal | Action |
|-|-|-|
| `tre` | `0x0000000B` | If `lft` is `1` then set `dst` to `rgt`. |
| `fls` | `0x0000000C` | If `lft` is `0` then set `dst` to `rgt`. |

## Information

| Opcode | Hexadecimal | Action |
|-|-|-|
| `inf` | `0x0000000D` | Use `lft` as **Main ID** and use `rgt` as **Sub ID** to query information then write value to `dst`. |

## System

| Opcode | Hexadecimal | Action |
|-|-|-|
| `sys` | `0x0000000E` | Trigger **system** with `lft` and `rgt` then return value to `dst`. |
| `wit` | `0x0000000F` | If `en` enable, wait for **system**. Else do not do anything. |