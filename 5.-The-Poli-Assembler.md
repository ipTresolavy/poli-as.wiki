The assembler is the final stage in the process of translating assembly language into machine code. It takes the tokens produced by the `Tokenizer` and the symbol table created by the `Symbolizer` and transforms them into a fully formed relocatable ELF file. This file can then be fed to a linker that will generate an executable file. The assembler makes use of the lexer, which is explained briefly below. In the end, the actual assembler operation is elucidated.

# The Lexer

The `Lexer` in the Poli Assembler serves as an intermediary between the `Tokenizer` and the `Assembler`. Its primary function is to process the tokens produced by the `Tokenizer`, replacing symbolic references with actual addresses and converting high-level assembly instructions into low-level machine operations.

When the `Lexer` processes a line of tokens, it first replaces any symbolic labels with their corresponding memory addresses using the symbol table built by the `Symbolizer`. This is crucial for converting the symbolic assembly code into concrete operations that the processor can execute. The `Lexer` also handles pseudo-operations—high-level assembly instructions that don't directly map to machine code. These pseudo-ops are replaced with one or more standard instructions that achieve the same effect.

The `Lexer` then identifies the type of instruction in the line—whether it’s a logical arithmetic operation, a move operation, a branch operation, or a load/store operation—and parses the operands accordingly. Each parsed instruction is converted into a `CpuOperation`, which represents the machine-level operation that will be written to the output ELF file.

In addition to parsing instructions, the `Lexer` is responsible for tracking the current address within the code. As it processes each line, it increments the address to reflect the size of the instruction, ensuring that all memory references are correctly calculated.

# The Assembler

The `Assembler` is the final stage in the Poli Assembler's translation process, responsible for generating the final machine code output in the form of a relocatable ELF file. It combines the tokens produced by the `Tokenizer`, the address resolutions made by the `Lexer`, and the symbol table built by the `Symbolizer` to create a complete and functional machine code representation of the input assembly code.

The `Assembler` begins by iterating through each line of tokens. For each line, it determines the type of content—whether it is a directive, an instruction, or data—and processes it accordingly. If the line contains a section directive (e.g., `.text`, `.data`, or `.bss`), the `Assembler` switches the current section, ensuring that instructions and data are placed in the appropriate section of the ELF file.

When encountering an instruction, the `Assembler` relies on the `Lexer` to parse the instruction and convert it into machine code. The `Lexer` processes the instruction and its operands, handling any pseudo-ops and resolving symbolic references. The resulting machine code is then added to a buffer, which accumulates the binary data for the current section.

The `Assembler` also manages unresolved symbol references. During the first pass, some labels may not have been resolved by the `Symbolizer`. The `Assembler` tracks these unresolved references and ensures that they are correctly linked or adjusted when creating the final ELF file. This step makes it possible for the relocatable object file generated to be linked with other files or loaded at different memory addresses.

Once all lines have been processed, the `Assembler` finalizes the sections and symbols. It writes the buffered machine code into the ELF file, creates symbol entries, and generates relocation entries for any symbols that need to be adjusted during linking. The result is a fully formed ELF file that adheres to the ARMv7 architecture's specifications and can be linked or executed as part of a larger program.

The `Assembler` is the component that synthesizes all the previous stages of the assembly process—tokenization, symbolization, and lexical analysis—into a final, relocatable machine code output.