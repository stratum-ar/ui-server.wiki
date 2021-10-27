# UI Server Info

## Request structure

The UI server will be accepting connections on **TCP port 50666**. The content of a single request is formatted using the following template:

| Length (B) | Value | Description |
|-|-|-|
| 1 | `n` | **Number of drawing commands (max. 255)** |
| 2 | `size` | **Entire payload length in bytes** |
| ? | ? | Drawing command #1 |
| 1 | `01h` | **Command separator** |
| ? | ? | Drawing command #2 |
| 1 | `01h` | **Command separator** |
| ? | ? | ... |
| 1 | `02h` | **End of payload** |

Multiple-byte elements are stored in **big-endian** order. In case of any errors in the data (unknown operation, lack of separators, etc.), the entire request is discarded and no changes are reflected in the displayed graphics.

### Command structure

| Length (B) | Value | Description |
|-|-|-|
| 1 | `code` | **Command type** |
| ? | ? | Command arguments |