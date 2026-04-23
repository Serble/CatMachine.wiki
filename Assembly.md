# Cat Assembly Language Specification

## Labels
Labels just define absolute memory addresses that can then be used as constants throughout the code.
A label is defined by writing the label name followed by a colon (`:`) at the beginning of a line. For example:
```asm
start:
    ; code here
```
Labels can be used in place of immediate values in instructions. For example:
```asm
    JMP start  ; Jump to the address defined by the label 'start'
```
Labels must be unique within a program. Duplicate labels will error.
Labels can however be local and are scoped to the nearest global label. Local labels start with a dot (`.`). For example:
```asm
main:
    .loop:
        ; code here
        JMP .loop  ; Jump to the local label '.loop'
```
Local labels cannot be duplicated within the same global label scope, but can be reused in different global label scopes.
Labels can be defined before or after they are used in the code. The assembler will resolve the addresses during assembly.

## Comments
Commands are supported, all text after a semicolon (`;`) on a line is considered a comment and ignored by the assembler. For example:
```asm
    MOV R1, R2  ; This is a comment
    ; This entire line is a comment
```

## Data Directives
Data directives are used to directly insert data instead of encoding an instruction. The following data directives
will directly define data in memory:
- `D8` (Define Byte): Defines one or more bytes (8 bits each).
- `D16` (Define Short): Defines one or more shorts (16 bits each).
- `D32` (Define Word): Defines one or more words (32 bits each).
- `DSTR` (Define String): Defines bytes from a string literal, not null-terminated by default.
- `RES8` (Reserve Byte): Places a certain number of 0x00 bytes in the file.
- `RES16` (Reserve Short): Places a certain number of 0x0000 shorts in the file.
- `RES32` (Reserve Word): Places a certain number of 0x00000000 words in the file.

For examples:
```asm
mydata:
    D8  0x12, 0x34, 0x56       ; Defines three bytes
    D16 0x1234, 0x5678         ; Defines two shorts
    D32 0x12345678, 0x9ABCDEF0 ; Defines two words
    DSTR "Hello, World!\n\0"   ; Defines bytes for the string (including null terminator and newline)

    RES8 4                     ; Same as D8 0, 0, 0, 0
    RES16 4                    ; Same as D16 0, 0, 0, 0
    RES32 3                    ; Same as D32 0, 0, 0
```

## Calling Convention

| Register | Use |
|----------|-----|
|  r0      | return value |  
|  r1      | first argument |  
|  r2      | second argument |  
|  r3      | third argument |  
| stack    | the rest of the arguments |

r0-3 inc is clobbered (Caller preserved)  
rest is not clobbered (Callee preserved)

For stack args they should be pushed right to left so that they can be popped in the natural order.

For example:  
```
1st Arg: a
2nd Arg: b
3rd Arg: c
4th Arg: d
5th Arg: e
6th Arg: f
```

then:
```asm
mov r1, a
mov r2, b
mov r3, c
push f
push e
push d
call someFunc
```

## Memory Access
To specify that you want to access memory, wrap the address source in `[]`. For example:
```asm
    MOV R1, [R2]      ; Load the value from the memory address in R2 into R1
    MOV [0x1000], R3  ; Store the value in R3 into memory address 0x1000
```

## Defines and Values
Any constant, label, or number literal may be used where numbers go. For example:
```asm
JMP 0x00
JMP main
JMP variablename
```
are all valid, as long as those labels/constants exist.

You may define constants using  
```asm
#const VAR_NAME, value
```
The value of the constant can also be any numerical input, including a label.

As well as using a mix of these types, you may also combine them in mathematical expressions,
that will be evaluated at compile time. The order in which you define constants is
also meaningless, you may use them before they are defined. For example:

```asm
#const A, 5
#const B, A*7 + 1
#const C, B-main

main:
    JMP A+C/B
```
Although this would likely cause a runtime error this is completely valid syntax.
And all these values will be evaluated just fine. But be careful, circular dependencies
will cause errors.

## Macros
You may define small code snippets called macros which can be used like an
instruction would and get expanded at assemble time.
```asm
#macro debug, 1
push r1
mov r1, $1
int 0x90
pop r1
#endmacro
```
> Here is an example of a debug macro which preserves r1 and debug prints
> the number passed through. To use it you would simply write:
> `debug SOMENUMBER` or `debug r1`.

The `, 1` specifies how many arguments the macro has. Each
argument is referenced as `$NUM` where NUM is the number of 
the argument starting from 1 (first arg is `$1`). These arguments
are textually replaced at assemble time, so you can have whatever
you like in them.

Example macro that prints 3 numbers:
```asm
#define A, 7+8

#macro print_three, 3
mov r1, $1
int 0x90
mov r1, $2
int 0x90
mov r1, $3
int 0x90
#endmacro

main:
    mov r4, 0xFF
    print_three A, main - 3, r4
```