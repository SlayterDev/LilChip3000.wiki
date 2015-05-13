Welcome to the LilChip3000 wiki!

Want code? See [sample programs](https://github.com/SlayterDev/LilChip3000/wiki/Sample-Programs)

| Contents |
| -------- |
| [Registers](https://github.com/SlayterDev/LilChip3000/wiki#registers) |
| [Stack](https://github.com/SlayterDev/LilChip3000/wiki#stack) |
| [Instruction Set](https://github.com/SlayterDev/LilChip3000/wiki#instruction-set) |
| [Syntax Notes](https://github.com/SlayterDev/LilChip3000/wiki#syntax-notes) |
| [Comments](https://github.com/SlayterDev/LilChip3000/wiki#comments) |
| [Branching & Labels](https://github.com/SlayterDev/LilChip3000/wiki#branching--labels) |
| [Jumping](https://github.com/SlayterDev/LilChip3000/wiki#jumping) |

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

#### Instruction Set
| Instruction | Description | Usage | Example |
| ----------- | ----------- | ----- | ------- |
| PSH | **Push:** Push an integer onto the stack. | `PSH val` | `PSH 5` |
| PSHR | **Push Register:** Push the value of the specified register onto the stack. | `PSHR reg` | `PSHR A` |
| ADD | **Add:** Pop the top two items from the stack, add them, then push the result to the stack. | `ADD` | `ADD` |
| ADDI | **Add Immediate:** Add the specified value to the specified register. | `ADDI reg val` | `ADD A 5` |
| SUB | **Subtract:** Pop the top two items from the stack, subtract the second item from the top item, then push the result to the stack. | `SUB` | `SUB` |
| SUBI | **Subtract Immediate:** Subtract the specified value from the specified register. | `SUBI reg val` | `SUBI A 5` |
| POP | **Pop:** Pop the top item from the stack and log it to the console. | `POP` | `POP` |
| POPR | **Pop Register:** Pop the top item from the stack and store it in the specified register. | `POPR reg` | `POPR A` |
| SET | **Set:** Set a register to the given integer value. | `SET reg val` | `SET A 10` |
| MOV | **Move:** Move the value from the source register into the destination register | `MOV destination source` | `MOV B A` |
| LOG | **Log:** Log the specified register to the console. | `LOG reg` | `LOG A` |
| PUTC | **Put Character:** Print the ascii value of the given register to the console. | `PUTC reg` | `PUTC A` |
| PUTD | **Put Decimal:** Print the decimal value of the given register to the console. | `PUTD reg` | `PUTD A` |
| JMP | **Jump:** Jump to the specified address in the program. | `JMP addr` | `JMP Loop` |
| JNZ | **Jump if not zero:** Jump to the specified address in the program if the specified register is not zero. | `JNZ reg addr` | `JNZ A 25` |
| JLT | **Jump if less than:** Jump to the specified address in the program if the first register is less than the second register. | `JLT reg reg addr` | `JLT A B Loop` |
| JGT | **Jump if greater than:** Jump to the specified address in the program if the first register is greater than the second register. | `JGT reg reg addr` | `JGT A B Loop` |
| JRE | **Jump if equal:** Jump to the specified address in the program if the first register is equal to the second register. | `JRE reg reg addr` | `JRE A B Loop` |
| HLT | **Halt:** Terminate the program. | `HLT` | `HLT` |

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