#### Hello World
This program pushes [ascii](http://asciitable.com) character values to the stack to spell "Hello, World!". It then uses a small loop to pop these values into the `A` register and print them to the console using the `PUTC` instruction.

**Code**

    PSH 10  ; \n
    PSH 33  ; !
    PSH 100 ; d
    PSH 108 ; l
    PSH 114 ; r
    PSH 111 ; o
    PSH 87  ; W
    PSH 32  ; ' '
    PSH 111 ; o
    PSH 108 ; l
    PSH 108 ; l
    PSH 101 ; e
    PSH 72  ; H

    SET B 13 ; Loop 13 times (i)

    Loop: POPR A
	  PUTC A
	  SUBI B 1 ; i--
	  JNZ B Loop

    HLT

#### Fibonacci Sequence
This program prints the first 10 numbers of the Fibonacci Sequence.

    ; Fibonacci sequence to 10 terms
    ; A = Number of iterations
    ; B = First
    ; C = Second
    ; D = Next
    ; E = Loop Counter

    SET A 10
    SET B 0
    SET C 1
    SET E 0
    SET F 10 ; Newline

    MOV D E
    PUTD D
    PUTC F
    ADDI E 1
    MOV D E
    PUTD D
    PUTC F
    ADDI E 1

    Loop: PSHR B
	  PSHR C
	  ADD
	  POPR D
	  MOV B C
	  MOV C D
	  PUTD D
	  PUTC F
	  ADDI E 1
	  JLT E A Loop
	  HLT