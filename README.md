# COA_LAB-11

# Computer Architecture Lab

## Lab 11 – Implementation of Data Memory

### Lab Description

The purpose of this lab was to understand the design and implementation of Data Memory for a RISC-V RV32I processor using Verilog HDL. The Data Memory stores and retrieves 32-bit data words during program execution. The design was implemented using a memory array with 1024 locations, each capable of storing a 32-bit word. The module was tested using a Verilog testbench to verify write operations, read operations, write enable functionality, memory initialization, and asynchronous data access.

The tasks implemented in this lab were:

1. Design and Implementation of Data Memory Using Verilog HDL
2. Testing and Verification of Data Memory Using a Testbench
3. Verification of Memory Read and Write Operations

### Task 1 – Design and Implementation of Data Memory Using Verilog HDL

A Data Memory module was designed using Verilog HDL for a RISC-V RV32I processor. The module consisted of a memory array containing 1024 words, with each word having a width of 32 bits. The design included a clock input, write enable signal, 32-bit data input, 10-bit address input, and 32-bit data output. Write operations were performed only on the rising edge of the clock when the write enable signal was active. The memory locations were initialized to zero to prevent unknown values at startup. The output was connected directly to the selected memory location to provide asynchronous read functionality.

### Task 2 – Testing and Verification of Data Memory Using a Testbench

A Verilog testbench was developed to verify the functionality of the Data Memory module. A clock signal was generated, and separate tasks were created to write data into memory and check stored values. Different test cases were performed to verify that data could be written and read correctly. The testbench also checked the initial memory values to ensure that no unknown values appeared on the output. Simulation results were used to verify the correct operation of the memory module.

### Task 3 – Verification of Memory Read and Write Operations

Different test cases were performed to verify the Data Memory functionality. These included writing a 32-bit value to a memory location and reading it back, checking that memory contents remained unchanged when the write enable signal was disabled, testing the first and last memory locations, and overwriting an existing memory location with new data. An additional test verified asynchronous read functionality by checking the output after changing the address without requiring another clock edge. All test cases were used to confirm the correct behavior of the Data Memory module.

### Software Used

- ModelSim
- Verilog 

### Conclusion

This lab provided practical experience in designing and implementing a Data Memory module for a RISC-V RV32I processor using Verilog HDL. It helped develop an understanding of memory arrays, address selection, clock-based write operations, write enable control, and asynchronous read operations. The testbench simulations verified the correct functionality of the memory module, including initialization, reading, writing, and overwriting data at different memory locations.
