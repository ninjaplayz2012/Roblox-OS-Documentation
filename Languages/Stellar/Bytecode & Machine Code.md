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
# Sections
There will be 3 sections of the code, and based on where the section is you can do different things, the first section is the data section , if you create your own data section in embedded bytecode it will automatically be combined with the automatically generated data section. The data sections will not be seen as much as other sections as the bytecode converter will simplify expressions such as 10 + 20 to 30, in this case it simplifies all literals that can be simplified. Next is the BSS section which allows for the pre-allocation of buffers in ram. And then there's the text section, this section holds your actual program where you will give all the instructions.
## Data Section
The data section is defined using `{STASM icon} section .data` like in NASM, this section expects literals, allowing you to define static/global variables. The basic format of variables would be `{STASM icon} VariableName d* ...`, this is how you can define any variable, here's a breakdown: Variable Name is the name of the variable, d* is the define keyword with the "\*\" being the size of the data being defined here's a table of the different define keywords:

| Define Type | Name        | Size (Bits) | Description                                                                                                                                         |
| ----------- | ----------- | ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| db          | Byte        | 8 Bits      | Defines a value that can take up to 8 bits or 1 byte, usually used for characters/strings or a boolean bitmask/bitset.                              |
| dw          | Word        | 16 Bits     | Defines a value using a word which is 16 bits or 2 bytes, this can be used for ints in range: $0...2^{16}-1$ (signed) and $0...2^{15}-1$ (unsigned) |
| dd          | Double Word | 32 Bits     | Defines a 32-bit value, used for standard signed/unsigned integers                                                                                  |
| dq          | Quad Word   | 64 Bits     | Defines a 64-bit value, used for larger signed/unsigned integers                                                                                    |
Then the "..." is the value(s) you're putting in the variable, there are 2 ways you can format this, first in an array like structure where you do `{STASM icon} VariableName d* V1, V2, ..., VN`, or as a regular variable storing one value like this `VariableName d* Value`
## BSS Section
The BSS section or the block started by symbol section, is used to reserve a block of memory or a buffer to a symbol/label. This section as suggested before is used to reserve a buffer, to do this you use the .res* keywords which are used to reserve different sizes of buffers, they use the format: `{STASM icon} BufferName .res* Size`, where Buffer Name is the name of the reserved buffer, .res* is the reserve keyword having the same sizes as the define keyword and more being:

| Define Type  | Name                    | Size (Bits) | Size (Bytes) | Use Case                                                                    |
| ------------ | ----------------------- | ----------- | ------------ | --------------------------------------------------------------------------- |
| .resb        | Byte                    | 8 Bits      | 1 Byte       | Character buffers, strings, raw byte arrays                                 |
| .resw        | Word                    | 16 Bits     | 2 Bytes      | 16-bit integers (`{c}short`)                                                |
| .resd        | Double Word             | 32 Bits     | 4 Bytes      | 32-bit integers, single-precision floats (`{c}int` & `{c}float`)            |
| .resq        | Quadword                | 64 Bits     | 8 Bytes      | 64-bit integers, pointers, double-precision floats (`{c}long`& `{c}double`) |
| .rest        | Ten Byte                | 80 Bits     | 10 Bytes     | Extended-precision x87 floating-point values                                |
| .reso/.resdq | Octword/Double Quadword | 128 Bits    | 16 Bytes     | 128-bit integers, XMM (SSE) register values                                 |
| .resy        | Y-Word                  | 256 Bits    | 32 Bytes     | YMM (AVX) register values                                                   |
| .resz        | Z-Word                  | 512 Bits    | 64 Bytes     | ZMM (AVX-512) register values                                               |
Finally, size is a number which represents how many of this you want to reserve, for example doing: `{STASM icon} Buffer1 .resb 10` would be the same as `{STASM icon} Buffer1 .rest 1` they both reserve 10 bytes of memory.
## Text Section
This section will hold the actual instructions, we've covered each register and the data keywords, now we'll be covering the actual functions which allow you to perform operations on the registers or specific sections of memory. 
### Arithmetic Operations
