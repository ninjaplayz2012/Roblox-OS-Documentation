# Information
Bytecode is the basis of everything the compiler can do, it also acts as an assembly type language, due to this you are allowed to directly embed bytecode using the `{Stellar icon} extern "ByteCode" {}` format. The bytecode will be formatted like NASM + GCC assembly, this will allow for  register based encoding, these next few sections will cover every register and some basic information before we start.
## Logos
These are the official logos for the STASM bytecode, since it's embeddable you can obviously directly run STASM bytecode files, so here's the official logo + icon:
![[STASM Logo.png|286]]                                       ![[STASM Icon.png|285]]
The first one represents the logo, the second being the Icon. The intended use is for the Icon to be used for any 

## Registers
There will be multiple registers based  on the NASM + GCC assembly, registers allow you to store data up to 64 bits. Based on what register you use, you can access different parts of the register, like show in the example below:
![[Registers.png|700]]
Here's a full list of the  64-Bit Integer registers as show above:

| 64-bit | 32-bit | 16-bit | 8-bit (Low / High) | Description / Primary Use    |
| ------ | ------ | ------ | ------------------ | ---------------------------- |
| RAX    | EAX    | AX     | AL / AH            | Accumulator (Callee-saved)   |
| RBX    | EBX    | BX     | BL / BH            | Base register (Callee-saved) |
| RCX    | ECX    | CX     | CL / CH            | Counter (Callee-saved)       |
| RDX    | EDX    | DX     | DL / DH            | Data (Callee-saved)          |
| RSI    | ESI    | SI     | SIL                | Source index (Callee-saved)  |
| RDI    | EDI    | DI     | DIL                | Dest index (Callee-saved)    |
| RBP    | EBP    | BP     | BPL                | Base pointer (Callee-saved)  |
| RSP    | ESP    | SP     | SPL                | Stack pointer (Callee-saved) |
| R0     | R0D    | R0W    | R0B                | Return Value (Volatile)      |
| R1-4   | R1-4D  | R1-4W  | R1-4B              | Arguments 1-4 (Volatile)     |
| R5-23  | R5-23D | R5-23W | R5-23B             | General use (Callee-saved)   |
## Sections
There will be 3 sections of the code, and based on where the section is you can do different things, the first section is the data section , if you create your own data section in embedded bytecode it will automatically be combined with the automatically generated data section. The data sections will not be seen as much as other sections as the bytecode converter will simplify expressions such as 10 + 20 to 30, in this case it simplifies all literals that can be simplified. Next is the BSS section which allows for the pre-allocation of buffers in ram. And then there's the text section, this section holds your actual program where you will give all the instructions.
### Data Section
The data section is defined using `{STASM icon} section .data` like in NASM, this section expects literals, allowing you to define static/global variables. The basic format of variables would be `{STASM icon} VariableName d* ...`, this is how you can define any variable, here's a breakdown: 