Welcome to the LilChip3000 wiki!

#### Registers
The LilChip3000 has 8 registers:

| Resgister | Purpose |
| --------- | ------- |
| A - F | **General Purpose** Can hold any 32bit integer value. |
| IP | **Instruction pointer** Holds the address of the current instruction. |
| SP | **Stack pointer** Holds the address of the top of the stack. |

#### Stack
The stack holds 256 32bit integers.

#### Instruction Set
| Instruction | Description | Usage | Example |
| ----------- | ----------- | ----- | ------- |
| PSH | **Push:** Push an integer onto the stack. | `PSH val` | `PSH 5` |
| PSHR | **Push Register:** Push the value of the specified register onto the stack. | `PSHR reg` | `PSHR A` |
| ADD | **Add:** Pop the top two items from the stack, add them, then push the result to the stack. | `ADD` | `ADD` |
| SUB | **Subtract:** Pop the top two items from the stack, subtract the second item from the top item, then push the result to the stack. | `SUB` | `SUB` |
| POP | **Pop:** Pop the top item from the stack and log it to the console. | `POP` | `POP` |
| POPR | **Pop Register:** Pop the top item from the stack and store it in the specified register. | `POPR reg` | `POPR A` |
| SET | **Set:** Set a register to the given integer value. | `SET reg val` | `SET A 10` |
| MOV | **Move:** Move the value from the source register into the destination register | `MOV destination source` | `MOV B A` |
| LOG | **Log:** Log the specified register to the console. | `LOG reg` | `LOG A` |
| PUTC | **Put Character:** Print the ascii value of the given register to the console. | `PUTC reg` | `PUTC A` |
| JMP | **Jump:** Jump to the specified address in the program. | `JMP addr` | `JMP 25` |
| JNZ | **Jump if not zero:** Jump to the specified address in the program if the specified register is not zero. | `JNZ reg addr` | `JNZ A 25` |
| HLT | **Halt:** Terminate the program. | `HLT` | `HLT` |

#### Syntax Notes
###### Comments
Everything following a `;` will be considered a comment and ignored by the compiler

**Example**

    PSH 5 ; This is a comment

###### Branching & Labels
You can use labels to separate parts of your code and for jumping to other parts of code. A label must be inline with the first line of code with the section.

**Example**

    Loop: PSHR A     ; Define the loop label
          PSHR B
          SUB
          POPR A
          JNZ A Loop ; Jump back to Loop if A is not zero