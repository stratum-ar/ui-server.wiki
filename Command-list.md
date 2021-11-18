This page contains a list of all commands and their respective required arguments, as well as any data types used in the command specifications.

# Data types

All numbers are **unsigned integers** in **big-endian** order unless specified otherwise.

## `Color`

The Color data type specifies a single 24-bit color value, with each bit corresponding to the channel, laid out in the following order: `red` `green` `blue`

## `String`

A variable-length ASCII string:

| Data type | Description |
|-|-|
| `u8` | String length |
| `u8[n]` | String characters |

## `Alignment`

A single 8-byte value describing horizontal and vertical alignment of an element (text) inside a larger container:

|| Left | Center | Right |
|-|-|-|-|
| **Top** | `00h` | `01h` | `02h` |
| **Middle** | `10h` | `11h` | `12h` |
| **Bottom** | `20h` | `21h` | `22h` |

# Commands

todo