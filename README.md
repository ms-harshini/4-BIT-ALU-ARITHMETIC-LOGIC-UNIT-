# 4-Bit ALU using Verilog

## 📌 Project Overview

This project implements a **4-Bit Arithmetic Logic Unit (ALU)** using Verilog HDL.

An ALU is a fundamental digital circuit used inside processors and digital systems to perform arithmetic and logical operations.

This project supports:

* Addition
* Subtraction
* AND
* OR
* XOR
* NOT
* Increment
* Decrement

The design also generates:

* Carry flag
* Zero flag

---

## 🎯 Objective

The objective of this project is to design and verify a functional 4-bit ALU using Verilog HDL.

The project demonstrates:

* Combinational logic
* Arithmetic operations
* Boolean operations
* Operation selection
* Status flags
* Testbench development
* Simulation
* Waveform analysis

---

## 🛠️ Technologies Used

* Verilog HDL
* VS Code
* Icarus Verilog
* GTKWave
* ModelSim / QuestaSim
* GitHub

---

## 📂 Project Structure

```text
4-Bit-ALU/
│
├── README.md
├── src/
│   └── alu_4bit.v
├── testbench/
│   └── tb_alu_4bit.v
├── simulation/
│   └── simulation_results.txt
└── waveform/
    └── waveform.vcd
```

---

## 🔢 Inputs and Outputs

| Signal  | Width | Description           |
| ------- | ----: | --------------------- |
| A       | 4-bit | First operand         |
| B       | 4-bit | Second operand        |
| ALU_SEL | 3-bit | Operation selector    |
| RESULT  | 4-bit | ALU result            |
| CARRY   | 1-bit | Carry output          |
| ZERO    | 1-bit | Indicates zero result |

---

## 🎛️ ALU Operation Table

| ALU_SEL | Operation | Description |
| ------- | --------- | ----------- |
| `000`   | ADD       | A + B       |
| `001`   | SUBTRACT  | A - B       |
| `010`   | AND       | A & B       |
| `011`   | OR        | A | B       |
| `100`   | XOR       | A ^ B       |
| `101`   | NOT       | ~A          |
| `110`   | INCREMENT | A + 1       |
| `111`   | DECREMENT | A - 1       |

---

## ⚙️ Working Principle

The 3-bit `ALU_SEL` input selects the required operation.

For example:

```text
ALU_SEL = 000
```

selects addition.

```text
A = 0011
B = 0010
```

Therefore:

```text
RESULT = 0101
```

---

## ➕ Addition

For:

```text
A = 0011
B = 0010
```

the ALU performs:

```text
0011
+
0010
----
0101
```

Therefore:

```text
RESULT = 0101
CARRY  = 0
```

---

## ➖ Subtraction

For:

```text
A = 0110
B = 0010
```

the result is:

```text
0110 - 0010 = 0100
```

Therefore:

```text
RESULT = 0100
```

---

## 🔵 AND Operation

```text
1100
1010
----
1000
```

Therefore:

```text
RESULT = 1000
```

---

## 🟢 OR Operation

```text
1100
1010
----
1110
```

Therefore:

```text
RESULT = 1110
```

---

## 🟣 XOR Operation

```text
1100
1010
----
0110
```

Therefore:

```text
RESULT = 0110
```

---

## 🔄 NOT Operation

For:

```text
A = 1010
```

the result is:

```text
~1010 = 0101
```

Therefore:

```text
RESULT = 0101
```

---

## ⬆️ Increment Operation

For:

```text
A = 0101
```

the ALU performs:

```text
0101 + 0001 = 0110
```

Therefore:

```text
RESULT = 0110
```

---

## ⬇️ Decrement Operation

For:

```text
A = 0101
```

the ALU performs:

```text
0101 - 0001 = 0100
```

Therefore:

```text
RESULT = 0100
```

---

## 🚩 Status Flags

### Carry Flag

The carry flag is generated for addition and increment operations when the result exceeds 4 bits.

Example:

```text
1111 + 0001 = 1 0000
```

Therefore:

```text
CARRY  = 1
RESULT = 0000
```

---

### Zero Flag

The zero flag becomes `1` whenever:

```text
RESULT = 0000
```

For example:

```text
A = 0011
B = 0011

A - B = 0000
```

Therefore:

```text
ZERO = 1
```

---

## 📈 Waveform Generation

The testbench automatically creates:

```text
waveform/waveform.vcd
```

The waveform contains:

```text
A
B
ALU_SEL
RESULT
CARRY
ZERO
```

This allows all ALU operations to be observed graphically.

---

## ▶️ Simulation Using Icarus Verilog

Open the VS Code terminal inside the project directory.

### Compile

```bash
iverilog -o alu_sim src/alu_4bit.v testbench/tb_alu_4bit.v
```

### Run

```bash
vvp alu_sim
```

The simulation generates:

```text
waveform/waveform.vcd
```

---

## 📊 Open the Waveform

Use GTKWave:

```bash
gtkwave waveform/waveform.vcd
```

Add:

```text
A
B
ALU_SEL
RESULT
CARRY
ZERO
```

You can observe each operation changing the ALU output.

---

## 🖼️ Waveform Screenshot

After opening the waveform in GTKWave, save a screenshot as:

```text
waveform/waveform.png
```

Then add:

```markdown
## 📊 Simulation Waveform

![4-Bit ALU Waveform](waveform/waveform.png)
```

---

## 🧪 Testbench Verification

The testbench verifies all eight operations:

```text
ADD
SUBTRACT
AND
OR
XOR
NOT
INCREMENT
DECREMENT
```

It also verifies the zero-result condition.

---

## 📚 Concepts Demonstrated

* Arithmetic logic units
* Combinational logic
* Arithmetic circuits
* Boolean operations
* Operation selection
* Carry generation
* Zero detection
* Verilog case statements
* Testbench development
* Simulation
* VCD waveform generation

---

## 🔗 Block Diagram

```text
                 ┌───────────────┐
                 │               │
        A ──────►│               │
                 │     4-BIT     │
        B ──────►│      ALU      │──────► RESULT
                 │               │
   ALU_SEL ─────►│               │──────► CARRY
                 │               │──────► ZERO
                 └───────────────┘
```

---

## 🚀 Applications

ALUs are fundamental components of:

* CPUs
* Microprocessors
* Microcontrollers
* Digital signal processors
* FPGA systems
* Embedded systems
* Digital calculators
* Computer architecture

---

## 🚀 Future Improvements

This project can be extended to:

* 8-bit ALU
* 16-bit ALU
* 32-bit ALU
* Signed arithmetic
* Overflow flag
* Negative flag
* Multiplication
* Division
* Logical shifts
* Arithmetic shifts
* FPGA implementation

---

## 👩‍💻 Author

**Harshu**

B.Tech - Electronics and Communication Engineering

---

## 📄 License

This project is created for educational and academic purposes.
```verilog
`timescale 1ns/1ps

module alu_4bit (
    input  wire [3:0] A,
    input  wire [3:0] B,
    input  wire [2:0] ALU_SEL,
    output reg  [3:0] RESULT,
    output reg        CARRY,
    output reg        ZERO
);

    always @(*) begin

        // Default values
        RESULT = 4'b0000;
        CARRY  = 1'b0;

        case (ALU_SEL)

            // 000 - Addition
            3'b000: begin
                {CARRY, RESULT} = A + B;
            end

            // 001 - Subtraction
            3'b001: begin
                RESULT = A - B;
            end

            // 010 - AND
            3'b010: begin
                RESULT = A & B;
            end

            // 011 - OR
            3'b011: begin
                RESULT = A | B;
            end

            // 100 - XOR
            3'b100: begin
                RESULT = A ^ B;
            end

            // 101 - NOT A
            3'b101: begin
                RESULT = ~A;
            end

            // 110 - Increment A
            3'b110: begin
                {CARRY, RESULT} = A + 4'b0001;
            end

            // 111 - Decrement A
            3'b111: begin
                RESULT = A - 4'b0001;
            end

            default: begin
                RESULT = 4'b0000;
                CARRY  = 1'b0;
            end

        endcase

        // Zero flag
        if (RESULT == 4'b0000)
            ZERO = 1'b1;
        else
            ZERO = 1'b0;

    end

endmodule
```
```verilog
`timescale 1ns/1ps

module tb_alu_4bit;

    reg [3:0] A;
    reg [3:0] B;
    reg [2:0] ALU_SEL;

    wire [3:0] RESULT;
    wire CARRY;
    wire ZERO;

    alu_4bit DUT (
        .A(A),
        .B(B),
        .ALU_SEL(ALU_SEL),
        .RESULT(RESULT),
        .CARRY(CARRY),
        .ZERO(ZERO)
    );

    // Waveform generation
    initial begin
        $dumpfile("waveform/waveform.vcd");
        $dumpvars(0, tb_alu_4bit);
    end

    initial begin

        $display("==============================================================");
        $display("                     4-BIT ALU TEST");
        $display("==============================================================");
        $display("SEL | A    | B    | RESULT | CARRY | ZERO");
        $display("--------------------------------------------------------------");

        // ------------------------------------------------------
        // ADDITION
        // ------------------------------------------------------

        A = 4'b0011;
        B = 4'b0010;
        ALU_SEL = 3'b000;

        #10;

        $display(
            " %b | %b | %b |  %b  |   %b   |  %b",
            ALU_SEL, A, B, RESULT, CARRY, ZERO
        );

        // ------------------------------------------------------
        // SUBTRACTION
        // ------------------------------------------------------

        A = 4'b0110;
        B = 4'b0010;
        ALU_SEL = 3'b001;

        #10;

        $display(
            " %b | %b | %b |  %b  |   %b   |  %b",
            ALU_SEL, A, B, RESULT, CARRY, ZERO
        );

        // ------------------------------------------------------
        // AND
        // ------------------------------------------------------

        A = 4'b1100;
        B = 4'b1010;
        ALU_SEL = 3'b010;

        #10;

        $display(
            " %b | %b | %b |  %b  |   %b   |  %b",
            ALU_SEL, A, B, RESULT, CARRY, ZERO
        );

        // ------------------------------------------------------
        // OR
        // ------------------------------------------------------

        A = 4'b1100;
        B = 4'b1010;
        ALU_SEL = 3'b011;

        #10;

        $display(
            " %b | %b | %b |  %b  |   %b   |  %b",
            ALU_SEL, A, B, RESULT, CARRY, ZERO
        );

        // ------------------------------------------------------
        // XOR
        // ------------------------------------------------------

        A = 4'b1100;
        B = 4'b1010;
        ALU_SEL = 3'b100;

        #10;

        $display(
            " %b | %b | %b |  %b  |   %b   |  %b",
            ALU_SEL, A, B, RESULT, CARRY, ZERO
        );

        // ------------------------------------------------------
        // NOT A
        // ------------------------------------------------------

        A = 4'b1010;
        B = 4'b0000;
        ALU_SEL = 3'b101;

        #10;

        $display(
            " %b | %b | %b |  %b  |   %b   |  %b",
            ALU_SEL, A, B, RESULT, CARRY, ZERO
        );

        // ------------------------------------------------------
        // INCREMENT A
        // ------------------------------------------------------

        A = 4'b0101;
        B = 4'b0000;
        ALU_SEL = 3'b110;

        #10;

        $display(
            " %b | %b | %b |  %b  |   %b   |  %b",
            ALU_SEL, A, B, RESULT, CARRY, ZERO
        );

        // ------------------------------------------------------
        // DECREMENT A
        // ------------------------------------------------------

        A = 4'b0101;
        B = 4'b0000;
        ALU_SEL = 3'b111;

        #10;

        $display(
            " %b | %b | %b |  %b  |   %b   |  %b",
            ALU_SEL, A, B, RESULT, CARRY, ZERO
        );

        // ------------------------------------------------------
        // ZERO RESULT TEST
        // ------------------------------------------------------

        A = 4'b0011;
        B = 4'b0011;
        ALU_SEL = 3'b001;

        #10;

        $display(
            " %b | %b | %b |  %b  |   %b   |  %b",
            ALU_SEL, A, B, RESULT, CARRY, ZERO
        );

        $display("==============================================================");
        $display("Simulation completed successfully.");
        $display("==============================================================");

        $finish;

    end

endmodule
```
# 4-BIT ALU SIMULATION RESULTS

## Operation | A    | B    | RESULT | CARRY | ZERO

ADD       | 0011 | 0010 | 0101   |   0   |  0

SUBTRACT  | 0110 | 0010 | 0100   |   0   |  0

AND       | 1100 | 1010 | 1000   |   0   |  0

OR        | 1100 | 1010 | 1110   |   0   |  0

XOR       | 1100 | 1010 | 0110   |   0   |  0

NOT A     | 1010 | 0000 | 0101   |   0   |  0

INCREMENT | 0101 | 0000 | 0110   |   0   |  0

DECREMENT | 0101 | 0000 | 0100   |   0   |  0

ZERO TEST | 0011 | 0011 | 0000   |   0   |  1

==============================================================
Simulation completed successfully.
==================================
