# Pico_CTF

---

## Reverse Engineering

---

This doc will contain the learnings and draftings from youtube videos and online articles....

### What ARM Assembly?
- ARM is a RISC (Reduced instruction set Computing) processor and therefore has a simplified instruction set
- We can write a program using these mnemonics as instructions. 
- This program is called an Assembly language program, and the set of mnemonics that is used to represent a computer’s machine code is called the Assembly language of that computer. 

### ARM Registers
- R0-R12: can be used during common operations to store temporary values, pointers (locations to memory), etc.
- R14: LR (Link Register). When a function call is made, the Link Register gets updated with a memory address referencing the next instruction where the function was initiated from. Doing this allows the program return to the “parent” function that initiated the “child” function call after the “child” function is finished.
- R15: PC (Program Counter). The Program Counter is automatically incremented by the size of the instruction executed. This size is always 4 bytes in ARM state and 2 bytes in THUMB mode

### ARM Instructions 
- `MNEMONIC{S}{condition} {Rd}, Operand1, Operand2`
    - MNEMONIC     - Short name (mnemonic) of the instruction
    - {S}          - An optional suffix. If S is specified, the condition flags are updated on the result of the operation
    - {condition}  - Condition that is needed to be met in order for the instruction to be executed
    - { Rd}         - Register (destination) for storing the result of the instruction
    - Operand1     - First operand. Either a register or an immediate value 
    - Operand2     - Second (flexible) operand. Can be an immediate value (number) or a register with an optional shift

### More Instructions
- `ADD   R0, R1, R2` - Adds contents of R1 (Operand1) and R2 (Operand2 in a form of register) and stores the result into R0 (Rd)
- `ADD   R0, R1, #2` - Adds contents of R1 (Operand1) and the value 2 (Operand2 in a form of an immediate value) and stores the result into R0 (Rd)
- `MOVLE R0, #5` - Moves number 5 (Operand2, because the compiler treats it as MOVLE R0, R0, #5) to R0 (Rd) ONLY if the condition LE (Less Than or Equal) is satisfied
- `MOV   R0, R1, LSL #1` - Moves the contents of R1 (Operand2 in a form of register with logical shift left) shifted left by one bit to R0 (Rd). So if R1 had value 2, it gets shifted left by one bit and becomes 4. 4 is then moved to R0.

### Commands
- `MOV`     - Move data
- `MVN`     - Move and negate
- `ADD`     - Addition
- `SUB`     - Subtraction
- `MUL`     - Multiplication
- `LSL`     - Logical Shift Left
- `LSR`     - Logical Shift Right
- `ASR`     - Arithmetic Shift Right
- `ROR`     - Rotate Right
- `CMP`     - Compare
- `AND`     - Bitwise AND
- `ORR`     - Bitwise OR
- `EOR`     - Bitwise XOR
- `LDR`     - Load
- `STR`     - Store
- `LDM`     - Load Multiple
- `STM`     - Store Multiple
- `PUSH`    - Push on Stack
- `POP`     - Pop off Stack
- `B`       - Branch
- `BL`      - Branch with Link
- `BLX`     - Branch with Link and eXchange
- `BX`      - Branch and eXchange
- `SWI/SVC` - System Call

### Load and Store
- LDR is used to load something from memory into a register, and STR is used to store something from a register to a memory address.
- `LDR R2, [R0]   @ [R0]` - origin address is the value found in R0.
- `STR R2, [R1]   @ [R1]` - destination address is the value found in R1.
- LDR operation: loads the value at the address found in R0 to the destination register R2.
- STR operation: stores the value found in R2 to the memory address found in R1.
- Example: 
```bash 
.data          /* the .data section is dynamically created and its addresses cannot be easily predicted */
var1: .word 3  /* variable 1 in memory */
var2: .word 4  /* variable 2 in memory */

.text          /* start of the text (code) section */ 
.global _start

_start:
    ldr r0, adr_var1  @ load the memory address of var1 via label adr_var1 into R0 
    ldr r1, adr_var2  @ load the memory address of var2 via label adr_var2 into R1 
    ldr r2, [r0]      @ load the value (0x03) at memory address found in R0 to register R2  
    str r2, [r1]      @ store the value found in R2 (0x03) to the memory address found in R1 
    bkpt             

adr_var1: .word var1  /* address to var1 stored here */
adr_var2: .word var2  /* address to var2 stored here */
```

### Offset form: Immediate value as the offset
`STR    Ra, [Rb, imm]`
`LDR    Ra, [Rc, imm]`

### Offset form: Register as the offset

