# What is an assembler?

An assembler is a type of translator that converts assembly language, which is a human-readable form of machine instructions, into machine code, the binary code that a computer's processor can execute directly. This translation process is done on a one-to-one basis, meaning each line of assembly language corresponds to a single machine instruction.

Assembly language is closely tied to a computer's architecture, reflecting its memory organization, instruction set, and other hardware characteristics. This is why an assembler must be specifically designed for the architecture it is targeting. For example, an assembler for an ARM processor is different from one for an x86 processor because the underlying hardware instructions differ.

The main task of an assembler is to convert symbolic instructions into the corresponding machine instructions. However, it also handles various tasks such as resolving symbolic addresses, managing different instruction formats, and handling assembler directives. Directives are special instructions provided to the assembler to control the assembly process, such as specifying the starting address of the program or including external libraries.

Assemblers can be categorized into different types based on how they process the source code. A two-pass assembler, for instance, reads the entire source file twice. In the first pass, it gathers all label definitions and builds a symbol table, which maps symbolic names to memory addresses. In the second pass, it translates the instructions into machine code, using the symbol table to resolve addresses.

A one-pass assembler, on the other hand, reads the source file only once and must handle undefined symbols on the fly. This makes one-pass assemblers faster but less flexible, as they often produce absolute object files, which are tied to specific memory addresses, rather than relocatable ones, which can be loaded at different memory locations.

Assemblers have evolved over time, from simple "assemble-and-go" systems that load and execute code directly, to modern assemblers that produce complex, relocatable object files, which can be linked with other programs by a loader. This evolution reflects the increasing complexity of computer systems and the need for more sophisticated tools to manage that complexity.

# The Poli Assembler

The assembler here described is a two-pass assembler, in the sense that it produces relocatable files. In fact, its only possible output are relocatable files in the format `ELF 32-bit LSB relocatable, ARM, EABI5 version 1 (SYSV), not stripped`. The assembler operation can be divided into the steps below:

1. The `Tokenizer` takes the lines of text from the Reader and breaks them down into individual tokens. These tokens represent the smallest units of meaning in the assembly language, such as instructions, registers, or labels;
2. The `Symbolizer` performs the first pass of the two-pass assembly process. During this phase, it scans through the tokens and builds a symbol table, which maps labels and other symbolic names to their corresponding memory addresses. It also handles directives that change the current section of the code (e.g., .text, .data) and updates the current address based on the size of the instructions and data;
3. Finally, the actual `Assembler` executes the second pass. During this pass, it uses the symbol table to resolve addresses and translates the assembly code into machine code, producing the final relocatable ELF file.

These steps will be explained in more detail in the subsequent sections.