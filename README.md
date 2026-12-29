# 8-bit-CPU-
8-Bit CPU
Overview NOT DONE

Designed and simulated a custom 8-bit CPU from scratch in Logisim, featuring a hardwired control unit, a custom 14-instruction ISA, and a fully functional datapath.

Architecture

The CPU was designed using digital logic components and consists of:

8-bit ALU: Performs arithmetic operations, including addition, subtraction, increment, and decrement.
Registers: Stores operands and intermediate results during execution.
Hardwired Control Unit: Generates control signals to coordinate instruction execution.
Program Counter: Tracks instruction addresses and supports conditional and unconditional branching.
Memory: Supports instruction storage and data read/write operations.
Status Flags: Includes zero and carry flags for conditional branching.

<img width="1096" height="1005" alt="image" src="https://github.com/user-attachments/assets/be75aec0-3de2-4ee2-939d-c28c6625f992" />


Instruction Set Architecture

The CPU implements 14 custom instructions, including:

Data Transfer: LDA, LDB, STA
Arithmetic: ADD, SUB, INC, DEC
Branching: JMP, JZ, JC
Output: OUT
Control: NOP, HLT

The complete instruction set, including opcodes, instruction lengths, and descriptions, is available in the ISA documentation.

Demonstration

A countdown program was developed to demonstrate instruction execution, arithmetic operations, and conditional branching.

The program:

Loads the value 10 into register A.
Outputs the current value.
Decrements register A.
Uses the zero flag to determine whether to continue looping.
Halts when the counter reaches zero.

Expected output: A, 9, 8, 7, 6, 5, 4, 3, 2, 1 (hexadecimal).

Video Link:
https://youtu.be/djBPLWYJId0

Tools Used
Logisim
Digital logic design
Custom instruction set architecture
Project Files
CPU.circ: Complete Logisim CPU simulation.
ISA.pdf: Instruction set architecture documentation.
Demonstration Video: CPU executing the countdown program.
