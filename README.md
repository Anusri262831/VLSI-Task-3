Task 03 – Simulate Testbench

Project Overview
This task focuses on simulating and verifying a Verilog testbench for a Digital Controller as part of the VLSI Design Internship.

The objective is to test all 16 possible binary input combinations and compare the expected output with the observed simulation output.

Objective
- Simulate the digital controller testbench.
- Verify all 16 input combinations.
- Perform three validation test cases.
- Compare expected and observed outputs.
- Capture simulation evidence.

Design Description
The Digital Controller is a combinational logic circuit with four inputs and one output.

Inputs:
- reset
- enable
- a
- b

Output:
- y

Boolean Expression
verilog
y = (~reset) & enable & a & b;


The output becomes HIGH only when reset is LOW and all other inputs are HIGH.

Tools Used
- EDA Playground
- Icarus Verilog Simulator
- Verilog HDL
- EPWave (for waveform viewing, if used)

Testbench Verification

The testbench performs:

1. 16 Truth Table Combinations: Tests every possible binary input combination.
2. Normal Case: Checks the output for valid input conditions.
3. Missing Input Case: Uses a high-impedance (Z) simulation value.
4. Constraint Violation: Uses an unknown (X) simulation value.

## Validation Results

| Test Case | Expected Output | Observed Output |
|---|---|---|
| Normal Case | 1 | Update after simulation |
| Missing Input | X | Update after simulation |
| Constraint Violation | X | Update after simulation |


Assumptions and Limitations
- The project uses synthetic practice data.
- The design is combinational and does not require a clock.
- X and Z are used as simulation test values.
- These simulation values do not represent actual missing CSV data.
- Observed results must be verified using the simulator output.

Conclusion
The digital controller testbench is used to verify the combinational logic through all 16 binary input combinations and additional validation scenarios. Simulation results and waveform evidence are documented for verification.

