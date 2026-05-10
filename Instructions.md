In Cat systems instructions are variably lengthed, depending on their arguments, this means that ROM files will be much smaller.

No instruction has more than 2 arguments, an argument may be one of the following:
- `r` - A register, encoded as a single byte (See IDs on the [Registers page](Registers))
- `i` or `i32` - A 32 bit value encoded as a little endian number using 4 bytes
- `i16` - A 16 bit value encoded as a little endian number using 2 bytes
- `i8` - An 8 bit value encoded as a single byte

- `rp` - A register that contains the target memory address, encoded the same as `r`
- `ip` - A 32 bit immediate memory address referencing the target memory, encoded the same as `i32`

The following table is available in CSV in the repository:

| OP Code | Instruction | Args    | Description                                                      | Cycles | Privledged |
|---------|-------------|---------|------------------------------------------------------------------|--------|------------|
| 00      | MOV MOV32   | r, r    |                                                                  | 2      | No         |
| 01      | MOV MOV32   | r, i    |                                                                  | 2      | No         |
| 02      | MOV MOV32   | r, rp   |                                                                  | 6      | No         |
| 03      | MOV MOV32   | r, ip   |                                                                  | 5      | No         |
| 04      | MOV MOV32   | rp, r   |                                                                  | 8      | No         |
| 05      | MOV MOV32   | rp, i   |                                                                  | 7      | No         |
| 06      | MOV MOV32   | ip, r   |                                                                  | 7      | No         |
| 07      | MOV MOV32   | ip, i   |                                                                  | 6      | No         |
| 08      | MOV16       | r, rp   | Move 16 bit value                                                | 6      | No         |
| 09      | MOV16       | r, ip   |                                                                  | 5      | No         |
| 0a      | MOV16       | rp, r   |                                                                  | 8      | No         |
| 0b      | MOV16       | rp, i16 |                                                                  | 7      | No         |
| 0c      | MOV16       | ip, r   |                                                                  | 7      | No         |
| 0d      | MOV16       | ip, i16 |                                                                  | 6      | No         |
| 0e      | MOV8        | r, rp   | Move 8 bit value                                                 | 6      | No         |
| 0f      | MOV8        | r, ip   |                                                                  | 5      | No         |
| 10      | MOV8        | rp, r   |                                                                  | 8      | No         |
| 11      | MOV8        | rp, i8  |                                                                  | 7      | No         |
| 12      | MOV8        | ip, r   |                                                                  | 7      | No         |
| 13      | MOV8        | ip, i8  |                                                                  | 6      | No         |
| 14      | ADD         | r, r    |                                                                  | 2      | No         |
| 15      | ADD         | r, i    |                                                                  | 2      | No         |
| 16      | SUB         | r, r    |                                                                  | 2      | No         |
| 17      | SUB         | r, i    |                                                                  | 2      | No         |
| 18      | UMUL        | r, r    |                                                                  | 8      | No         |
| 19      | UMUL        | r, i    |                                                                  | 8      | No         |
| 1a      | IMUL        | r, r    | Signed mult                                                      | 8      | No         |
| 1b      | IMUL        | r, i    | Signed mult                                                      | 8      | No         |
| 1c      | UDIV        | r, r    | First arg is result (floor), second arg is remainder             | 32     | No         |
| 1d      | IDIV        | r, r    | Signed div, First arg is result (floor), second arg is remainder | 32     | No         |
| 1e      | INT         | rb      | Masks r with 0xFF                                                | 64     | Yes        |
| 1f      | INT         | i8      |                                                                  | 64     | Yes        |
| 20      | PUSH PUSH32 | r       |                                                                  | 6      | No         |
| 21      | PUSH PUSH32 | i       |                                                                  | 6      | No         |
| 22      | PUSH16      | r       |                                                                  | 6      | No         |
| 23      | PUSH16      | i16     |                                                                  | 6      | No         |
| 24      | PUSH8       | r       |                                                                  | 6      | No         |
| 25      | PUSH8       | i8      |                                                                  | 6      | No         |
| 26      | POP POP32   | r       |                                                                  | 4      | No         |
| 27      | POP16       | r       |                                                                  | 4      | No         |
| 28      | POP8        | r       |                                                                  | 4      | No         |
| 29      | OR          | r, r    |                                                                  | 3      | No         |
| 2a      | OR          | r, i    |                                                                  | 3      | No         |
| 2b      | AND         | r, r    |                                                                  | 3      | No         |
| 2c      | AND         | r, i    |                                                                  | 3      | No         |
| 2d      | XOR         | r, r    |                                                                  | 3      | No         |
| 2e      | XOR         | r, i    |                                                                  | 3      | No         |
| 2f      | NOT         | r       |                                                                  | 2      | No         |
| 30      | JMP         | r, i    | moves ip to r + i and if r is 0xFF then just move to i           | 2      | No         |
| 31      | CMP         | r, r    |                                                                  | 2      | No         |
| 32      | CMP         | r, i    |                                                                  | 2      | No         |
| 33      | CMP         | i, r    |                                                                  | 2      | No         |
| 34      | CMP         | i, i    | silly                                                            | 2      | No         |
| 35      | JZ JE       | r, i    | jump if zero flag (also if numbers are equal)                    | 3      | No         |
| 36      | JNZ JNE     | r, i    | alias JNE                                                        | 3      | No         |
| 37      | JUL         | r, i    | Unsigned <                                                       | 3      | No         |
| 38      | JULE        | r, i    | Unsigned <=                                                      | 3      | No         |
| 39      | JUG         | r, i    | Unsigned >                                                       | 3      | No         |
| 3a      | JUGE        | r, i    | Unsigned >=                                                      | 3      | No         |
| 3b      | JIL         | r, i    | Signed <                                                         | 3      | No         |
| 3c      | JILE        | r, i    | Signed <=                                                        | 3      | No         |
| 3d      | JIG         | r, i    | Signed >                                                         | 3      | No         |
| 3e      | JIGE        | r, i    | Signed >=                                                        | 3      | No         |
| 3f      | CALL        | r, i    |                                                                  | 6      | No         |
| 40      | RET         |         |                                                                  | 4      | No         |
| 41      | CPY         | r, r    | source addr, length, r0 = destination addr                       | 256    | No         |
| 42      | CPY         | r, i    |                                                                  | 256    | No         |
| 43      | CPY         | i, r    |                                                                  | 256    | No         |
| 44      | CPY         | i, i    |                                                                  | 256    | No         |
| 45      | DI          |         | Disable interrupts                                               | 2      | Yes        |
| 46      | EI          |         | Enable interrupts                                                | 2      | Yes        |
| 47      | IN          | r, r    | output reg, port                                                 | 12     | Yes        |
| 48      | IN          | r, i    |                                                                  | 12     | Yes        |
| 49      | OUT         | r, r    | port, data                                                       | 12     | Yes        |
| 4a      | OUT         | r, i    |                                                                  | 12     | Yes        |
| 4b      | OUT         | i, r    |                                                                  | 12     | Yes        |
| 4c      | OUT         | i, i    |                                                                  | 12     | Yes        |
| 4d      | NOP         |         | Do nothing for 1 cycle                                           | 1      | No         |
| 4e      | SHL         | r, r    |                                                                  | 3      | No         |
| 4f      | SHL         | r, i    |                                                                  | 3      | No         |
| 50      | SHR         | r, r    |                                                                  | 3      | No         |
| 51      | SHR         | r, i    |                                                                  | 3      | No         |
| 52      | IRET        |         | Reads the stack frame to jump into virtual mode                  | 8      | Yes        |
| 53      | SETIT       | r       |                                                                  | 2      | Yes        |
| 54      | SETIT       | i       |                                                                  | 2      | Yes        |
| 55      | GETIT       | r       |                                                                  | 2      | Yes        |
| 56      | SETKSP      | r       |                                                                  | 2      | Yes        |
| 57      | SETKSP      | i       |                                                                  | 2      | Yes        |
| 58      | GETKSP      | r       |                                                                  | 2      | Yes        |
| 59      | SYSCALL     |         | Triggers an interrupt of 0x10                                    | 64     | No         |
