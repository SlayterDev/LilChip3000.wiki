Welcome to the LilChip3000 wiki!

Want code? See [sample programs](https://github.com/SlayterDev/LilChip3000/wiki/Sample-Programs)

| Contents |
| -------- |
| [Registers](https://github.com/SlayterDev/LilChip3000/wiki#registers) |
| [Stack](https://github.com/SlayterDev/LilChip3000/wiki#stack) |
| [Syntax Notes](https://github.com/SlayterDev/LilChip3000/wiki#syntax-notes) |
| [Comments](https://github.com/SlayterDev/LilChip3000/wiki#comments) |
| [Branching & Labels](https://github.com/SlayterDev/LilChip3000/wiki#branching--labels) |
| [Jumping](https://github.com/SlayterDev/LilChip3000/wiki#jumping) |
| [Data Section](https://github.com/SlayterDev/LilChip3000/wiki#data-section) |
| [Instruction Set](https://github.com/SlayterDev/LilChip3000/wiki#instruction-set) |

#### Registers
The LilChip3000 has 12 registers:

| Resgister | Purpose |
| --------- | ------- |
| A - F | **General Purpose** Can hold any 32bit integer value. |
| S0 - S2 | **Scratch Registers** Can hold any 32bit integer value. These get cleared when any jump instruction is made. |
| IP | **Instruction Pointer** Holds the address of the current instruction. |
| SP | **Stack Pointer** Holds the address of the top of the stack. |
| LR | **Link Register** Holds the return address to return to after a jump instruction. |

#### Stack
The stack holds 256 32bit integers.

#### Syntax Notes
The instruction set is not case sensitive.

###### Comments
Everything following a `;` will be considered a comment and ignored by the compiler

**Example**

    PSH 5 ; This is a comment

###### Branching & Labels
You can use labels to separate parts of your code and for jumping to other parts of code.

**Example**

    Loop: PSHR A     ; Define the loop label
          PSHR B
          SUB
          POPR A
          JNZ A Loop ; Jump back to Loop if A is not zero

###### Jumping
Whenever a jump is made (specifically by using `JMP`, `JNZ`, `JLT`, `JGT`, or `JRE`), the `lr` (link register) is set to the address of the instruction immediately following the jump. You can use this to return from a section of code to where the code was previously executing. This becomes useful to create function type behavior in your code.

**Example**

    SET A 10   ; Set A to 10
    SET B 20   ; Set B to 20
    JMP MyFunc ; Call the function
    PUTD A     ; Print the result
    HLT        ; Exit the program

    MyFunc:       ; Define the Label/Function
        PSHR A    ; Push A
        PSHR B    ; Push B
        ADD       ; Add them
        POPR A    ; Pop the result into A
        MOV IP LR ; Return from the function

###### Data Section
The LilChip3000 allows for 100 data entries of strings and integer arrays declared at the top of the source file. You can then load the address of these items and use them within your programs to do things like print strings or sum arrays.

**Declaring Data**

If you choose to have a data section in your program, it must be declared at the top of your file before any comments or code. The section must start with at least 4 "equal signs" (ex `====`) and end with at least 4 more on their own line. You must only have one data entry per line in the format of `type name value`. Types may be int or string. Integer arrays must be surrounded in curly braces (`{ }`) unless you are defining a single integer.

Data item names must be unique. They cannot be the same as a label that you have declared in the program. Data item names are also non case sensitive.

**Example**

    ====
    string helloStr "Hello, World!\n"
    int myArray {1, 2, 3, 4, 5}
    int life 42
    ====

    ; Everything else begins here
    
**Using Data items**

As of this writing, only two instructions support the use of data items (`LDA` and `PUTS`). `LDA` works by specifying the register to store the address of the data item, and the name of the data item specified in the data block.

**Example**

    LDA A helloStr
    PUTS A

#### Instruction Set
| Instruction | Description | Usage | Example |
| ----------- | ----------- | ----- | ------- |
| PSH | **Push:** Push an integer onto the stack. | `PSH val` | `PSH 5` |
| PSHR | **Push Register:** Push the value of the specified register onto the stack. | `PSHR reg` | `PSHR A` |
| ADD | **Add:** Pop the top two items from the stack, add them, then push the result to the stack. | `ADD` | `ADD` |
| ADDI | **Add Immediate:** Add the specified value to the specified register. | `ADDI reg val` | `ADD A 5` |
| SUB | **Subtract:** Pop the top two items from the stack, subtract the second item from the top item, then push the result to the stack. | `SUB` | `SUB` |
| SUBI | **Subtract Immediate:** Subtract the specified value from the specified register. | `SUBI reg val` | `SUBI A 5` |
| MUL | **Multiply:** Pop the top two items from the stack, multiply them, then push the result to the stack. | `MUL` | `MUL` |
| MULI | **Multiply Immediate:** Multiply the specified register by the specified value. | `MULI reg val` | `MULI A 5` |
| DIV | **Divide:** Pop the top two items from the stack, divide them, then push the result to the stack. | `DIV` | `DIV` |
| DIVI | **Divide Immediate:** Divide the specified register by the specified value. | `DIVI reg val` | `DIVI A 5` |
| POP | **Pop:** Pop the top item from the stack and log it to the console. | `POP` | `POP` |
| POPR | **Pop Register:** Pop the top item from the stack and store it in the specified register. | `POPR reg` | `POPR A` |
| SET | **Set:** Set a register to the given integer value. | `SET reg val` | `SET A 10` |
| MOV | **Move:** Move the value from the source register into the destination register | `MOV destination source` | `MOV B A` |
| SRL | **Shift Register Left:** Shift the specified register left by the specified number of bits. | `SRL reg val` | `SRL A 2` |
| SRR | **Shift Register Right:** Shift the specified register right by the specified number of bits. | `SRR reg val` | `SRR A 2` |
| LOG | **Log:** Log the specified register to the console. | `LOG reg` | `LOG A` |
| PUTC | **Put Character:** Print the ascii value of the given register to the console. | `PUTC reg` | `PUTC A` |
| PUTD | **Put Decimal:** Print the decimal value of the given register to the console. | `PUTD reg` | `PUTD A` |
| PUTS | **Put String:** Print the string starting at the address contained in the specified register to the console. | `PUTS reg` | `PUTS A` |
| JMP | **Jump:** Jump to the specified address in the program. | `JMP addr` | `JMP Loop` |
| JNZ | **Jump if not zero:** Jump to the specified address in the program if the specified register is not zero. | `JNZ reg addr` | `JNZ A 25` |
| JLT | **Jump if less than:** Jump to the specified address in the program if the first register is less than the second register. | `JLT reg reg addr` | `JLT A B Loop` |
| JGT | **Jump if greater than:** Jump to the specified address in the program if the first register is greater than the second register. | `JGT reg reg addr` | `JGT A B Loop` |
| JRE | **Jump if equal:** Jump to the specified address in the program if the first register is equal to the second register. | `JRE reg reg addr` | `JRE A B Loop` |
| LDA | **Load Data Address:** Load the address of the specified data section item into the specified address. Done by passing the name of the data section item to the instruction. | `LDA reg name` | `LDA A helloStr` |
| HLT | **Halt:** Terminate the program. | `HLT` | `HLT` |