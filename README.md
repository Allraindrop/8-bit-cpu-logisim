# 8-bit CPU Datapath and ALU Design

Rui Xiao · Logisim-evolution 5.1.0 · 2026

A digital logic and computer architecture project exploring an 8-bit arithmetic logic unit, clocked registers, instruction selection and controlled write-back.

## Circuit implementation

- Nine implemented ALU operation modules
- Two 8-bit operand registers and an operation-selected datapath
- Opcode-controlled multiplexing and register write-enable logic
- A 16-opcode instruction-set specification, including seven design-only instructions

## Open the design

1. Install [Logisim-evolution](https://github.com/logisim-evolution/logisim-evolution).
2. Download [CPU_Design.circ](CPU_Design.circ) and open it in Logisim-evolution 5.1.0.
3. Inspect the main circuit and ALU subcircuits. Use the component inputs and clock to test register updates and operation selection.
4. Refer to the [design report](CPU_Design_Report.docx) for the architecture, test cases, and documented results.

## Selected test observations

The design report records arithmetic boundary tests, selected ALU operations, register updates, and write-back protection. It differentiates combinational outputs from clocked register state. For example, 8-bit addition wraps modulo 256, and comparison is intended not to overwrite the operand registers.

## Implementation boundary

The circuit is an ALU and register datapath prototype, not a complete stored-program CPU. The program counter, instruction memory, and branch execution hardware are not implemented. Branches and additional operations are represented at the instruction-set design level; instruction-level traces are not end-to-end hardware execution tests.

## Files

- [CPU_Design.circ](CPU_Design.circ) — original Logisim circuit
- [CPU_Design_Report.docx](CPU_Design_Report.docx) — original design and verification report

## Attribution

Course project developed by Rui Xiao, with guidance during the design and debugging process and AI-assisted technical documentation
