# 8-bit CPU Datapath and ALU

**Rui Xiao | Logisim-evolution 5.1.0 | 2026**

A coursework-based technical case study in digital logic and computer architecture. This project explored how a small arithmetic logic unit (ALU), registers, and control logic cooperate to execute basic operations on 8-bit operands.

## Technical topics

- Binary arithmetic and fixed-width overflow behavior
- Combinational arithmetic and logical circuits
- Multiplexers and operation selection
- Clocked registers, data movement, and controlled write-back
- Instruction encoding and the distinction between an instruction-set design and its hardware implementation

## Project scope

The submitted Logisim design contains nine implemented ALU operation modules and a register-based datapath with control logic. The accompanying instruction-set design also describes additional operations and branch concepts that were not implemented in the circuit.

Testing covered arithmetic boundary conditions, selected integrated logic operations, and cases in which register writes should be suppressed. The project documentation distinguishes observed circuit behavior from instruction-level reasoning.

## Limitations and next steps

This prototype is not a complete stored-program processor: the program counter, instruction memory, and branch execution hardware were not implemented. Completing those components and adding an independent regression test suite would be natural next steps for a separate learning project.

## Attribution and availability

This portfolio summary describes completed coursework in computer architecture. The project involved guided design and debugging assistance, including AI assistance; this summary was prepared with AI assistance from the project records. It is not a claim of wholly unaided development.

To respect course-sharing and intellectual-property rules, the course prompt, submitted circuit, opcode table, assignment solutions, screenshots of the complete design, and report are not distributed here.
