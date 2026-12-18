# Experiment 04 – Magnitude Comparator Using Logic Gates and MSI Devices

![Experiment](https://img.shields.io/badge/EXPERIMENT-04-ec4899?style=for-the-badge)
![Domain](https://img.shields.io/badge/DOMAIN-Digital%20Electronics-2563eb?style=for-the-badge)
![Design](https://img.shields.io/badge/DESIGN-2%2F4%2F8%20Bit%20Comparator-16a34a?style=for-the-badge)

**Design and Verification of 2-bit, 4-bit and 8-bit Magnitude Comparators**

Equality Checking | Greater Than | Less Than | 7485 MSI Comparator

---

## ✨ Experiment Overview

A magnitude comparator is a combinational logic circuit used to compare two binary numbers. It determines whether the first number is greater than, less than, or equal to the second number.

This experiment is divided into four implementations:

| Part | Circuit | Implementation | Outputs |
|---|---|---|---|
| A | 2-bit equality comparator | Logic gates | A = B |
| B | 2-bit magnitude comparator | Logic gates | A > B, A = B, A < B |
| C | 4-bit magnitude comparator | 7485 MSI device | A > B, A = B, A < B |
| D | 8-bit magnitude comparator | Two cascaded 7485 devices | A > B, A = B, A < B |

## 🎯 1. Aim

To design and verify 2-bit equality and magnitude comparator circuits using logic gates, and to implement 4-bit and 8-bit magnitude comparators using the 7485 MSI device.

## 🧰 2. Components Required

| Component | Purpose |
|---|---|
| IC 7486 / 74LS86 | XOR gates |
| IC 7404 / 74LS04 | NOT gates |
| IC 7408 / 74LS08 | AND gates |
| IC 7432 / 74LS32 | OR gates |
| IC 7485 / 74LS85 | 4-bit magnitude comparator |
| Digital trainer kit | Circuit implementation |
| Connecting wires | Circuit connections |
| Regulated +5 V supply | TTL IC power supply |
| Input switches | Applying binary inputs |
| LEDs / logic indicators | Observing outputs |

*Use the exact IC family available in your laboratory. Check the trainer-kit supply and the specific manufacturer's datasheet before wiring.*

---

# PART A – 2-BIT EQUALITY COMPARATOR USING LOGIC GATES

## 🔵 3. 2-Bit Equality Comparator

### Theory

A 2-bit equality comparator checks whether two 2-bit binary numbers are identical.

Let:

- First number: A = A1A0
- Second number: B = B1B0
- Output: E

The output E is HIGH only when both corresponding bit pairs are equal.

### Boolean Expression

```text
E = (A1 XNOR B1) · (A0 XNOR B0)
```

Using XOR and NOT gates:

```text
E = (A1 XOR B1)' · (A0 XOR B0)'
```

### Complete Truth Table

| A1 | A0 | B1 | B0 | A = B (E) |
|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 0 | 1 |
| 0 | 0 | 0 | 1 | 0 |
| 0 | 0 | 1 | 0 | 0 |
| 0 | 0 | 1 | 1 | 0 |
| 0 | 1 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 | 1 |
| 0 | 1 | 1 | 0 | 0 |
| 0 | 1 | 1 | 1 | 0 |
| 1 | 0 | 0 | 0 | 0 |
| 1 | 0 | 0 | 1 | 0 |
| 1 | 0 | 1 | 0 | 1 |
| 1 | 0 | 1 | 1 | 0 |
| 1 | 1 | 0 | 0 | 0 |
| 1 | 1 | 0 | 1 | 0 |
| 1 | 1 | 1 | 0 | 0 |
| 1 | 1 | 1 | 1 | 1 |

### Logic Gate Circuit Diagram

```mermaid
flowchart LR
    A1["A1"] --> X1(("XOR"))
    B1["B1"] --> X1
    X1 --> N1["NOT"]
    A0["A0"] --> X2(("XOR"))
    B0["B0"] --> X2
    X2 --> N2["NOT"]
    N1 --> AND["AND"]
    N2 --> AND
    AND --> E["E = A = B"]
```

**Gate requirement:** Two XOR gates, two NOT gates and one AND gate. If XNOR gates are available, use two XNOR gates and one AND gate.

### Working Principle

1. Compare A1 with B1 using an XNOR function.
2. Compare A0 with B0 using another XNOR function.
3. AND the two equality results.
4. The output is 1 only when both numbers are equal.

### Example

```text
A = 10
B = 10

A1 XNOR B1 = 1
A0 XNOR B0 = 1

E = 1 AND 1 = 1

Therefore, A = B.
```

---

# PART B – 2-BIT MAGNITUDE COMPARATOR USING LOGIC GATES

## 🟣 4. 2-Bit Magnitude Comparator

### Theory

A magnitude comparator compares two binary numbers and produces three possible outputs:

- **A > B:** A is greater than B.
- **A = B:** A is equal to B.
- **A < B:** A is less than B.

Let A = A1A0 and B = B1B0.

The most significant bits are compared first. If they are equal, the least significant bits decide the result.

### Boolean Expressions

Define the equality of the most significant bit:

```text
E1 = A1 XNOR B1
```

Define the equality of the least significant bit:

```text
E0 = A0 XNOR B0
```

Greater-than output:

```text
G = A1B1' + E1A0B0'
```

Equal output:

```text
E = E1E0
```

Less-than output:

```text
L = A1'B1 + E1A0'B0
```

Here, G represents A>B, E represents A=B and L represents A<B.

### Complete Truth Table

| A1 | A0 | B1 | B0 | A>B (G) | A=B (E) | A<B (L) |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 0 | 0 | 0 | 0 | 0 | 1 | 0 |
| 0 | 0 | 0 | 1 | 0 | 0 | 1 |
| 0 | 0 | 1 | 0 | 0 | 0 | 1 |
| 0 | 0 | 1 | 1 | 0 | 0 | 1 |
| 0 | 1 | 0 | 0 | 1 | 0 | 0 |
| 0 | 1 | 0 | 1 | 0 | 1 | 0 |
| 0 | 1 | 1 | 0 | 0 | 0 | 1 |
| 0 | 1 | 1 | 1 | 0 | 0 | 1 |
| 1 | 0 | 0 | 0 | 1 | 0 | 0 |
| 1 | 0 | 0 | 1 | 1 | 0 | 0 |
| 1 | 0 | 1 | 0 | 0 | 1 | 0 |
| 1 | 0 | 1 | 1 | 0 | 0 | 1 |
| 1 | 1 | 0 | 0 | 1 | 0 | 0 |
| 1 | 1 | 0 | 1 | 1 | 0 | 0 |
| 1 | 1 | 1 | 0 | 1 | 0 | 0 |
| 1 | 1 | 1 | 1 | 0 | 1 | 0 |

### Logic Gate Circuit Diagram

```mermaid
flowchart TB
    A1["A1"] --> X1(("XNOR"))
    B1["B1"] --> X1
    X1 --> E1["E1"]

    A0["A0"] --> X0(("XNOR"))
    B0["B0"] --> X0
    X0 --> E0["E0"]

    E1 --> EQAND["AND"]
    E0 --> EQAND
    EQAND --> EQ["A = B"]

    A1 --> NOTB1["NOT B1"]
    B1 --> NOTB1
    A0 --> NOTB0["NOT B0"]
    B0 --> NOTB0

    A1 --> GT1["A1 AND B1'"]
    NOTB1 --> GT1
    E1 --> GT2["E1 AND A0 AND B0'"]
    A0 --> GT2
    NOTB0 --> GT2
    GT1 --> GTOR["OR"]
    GT2 --> GTOR
    GTOR --> G["A > B"]

    B1 --> LT1["A1' AND B1"]
    A1 --> NOTA1["NOT A1"]
    NOTA1 --> LT1
    E1 --> LT2["E1 AND A0' AND B0"]
    A0 --> NOTA0["NOT A0"]
    NOTA0 --> LT2
    B0 --> LT2
    LT1 --> LTOR["OR"]
    LT2 --> LTOR
    LTOR --> L["A < B"]
```

*The diagram expresses the Boolean implementation. In a physical circuit, use suitable multi-input gates or combine two-input gates in stages.*

### Working Principle

1. Compare the most significant bits A1 and B1.
2. If A1 is greater than B1, G becomes 1.
3. If A1 is less than B1, L becomes 1.
4. If A1 and B1 are equal, compare A0 and B0.
5. Only one of G, E or L is HIGH for each valid input pair.

### Example

```text
A = 10 (Decimal 2)
B = 01 (Decimal 1)

A > B = 1
A = B = 0
A < B = 0
```

---

# PART C – 4-BIT MAGNITUDE COMPARATOR USING 7485 MSI DEVICE

## 🟠 5. 4-Bit Magnitude Comparator

### Theory

The 7485 is a 4-bit magnitude comparator MSI (Medium Scale Integration) device.

It compares two 4-bit binary numbers and provides three outputs:

- A>B
- A=B
- A<B

The IC also has three cascade inputs, allowing multiple comparator ICs to be connected for comparing longer binary words.

### Block Diagram

```mermaid
flowchart LR
    A["A3 A2 A1 A0"] --> IC["7485<br/>4-bit Magnitude Comparator"]
    B["B3 B2 B1 B0"] --> IC
    INIT["Cascade inputs<br/>I(A<B)=0<br/>I(A=B)=1<br/>I(A>B)=0"] --> IC
    IC --> GT["A > B"]
    IC --> EQ["A = B"]
    IC --> LT["A < B"]
```

### 4-Bit Comparator Truth / Functional Table

A full 4-bit comparator has 256 possible input pairs (16 values of A × 16 values of B). The following functional table defines the output for every one of those combinations.

| Condition | A>B | A=B | A<B |
|---|:---:|:---:|:---:|
| A is greater than B | 1 | 0 | 0 |
| A is equal to B | 0 | 1 | 0 |
| A is less than B | 0 | 0 | 1 |

### Sample Verification Table

| A (Binary) | B (Binary) | Decimal A | Decimal B | A>B | A=B | A<B |
|:---:|:---:|---:|---:|:---:|:---:|:---:|
| 0000 | 0000 | 0 | 0 | 0 | 1 | 0 |
| 0011 | 0010 | 3 | 2 | 1 | 0 | 0 |
| 0101 | 0110 | 5 | 6 | 0 | 0 | 1 |
| 1010 | 1010 | 10 | 10 | 0 | 1 | 0 |
| 1100 | 1011 | 12 | 11 | 1 | 0 | 0 |
| 0111 | 1000 | 7 | 8 | 0 | 0 | 1 |
| 1111 | 0000 | 15 | 0 | 1 | 0 | 0 |
| 0001 | 1111 | 1 | 15 | 0 | 0 | 1 |

### 7485 MSI Device Pin Diagram

The following is a **top-view DIP-16 pin arrangement**. Confirm the package orientation and exact part marking before wiring.

```text
                 7485 / 74LS85
              +-----------------+
       B3   1  |                 | 16  VCC
 I(A<B)   2  |                 | 15  A3
 I(A=B)   3  |                 | 14  B2
 I(A>B)   4  |                 | 13  A2
 O(A>B)   5  |                 | 12  A1
 O(A=B)   6  |                 | 11  B1
 O(A<B)   7  |                 | 10  A0
       GND  8  |                 |  9  B0
              +-----------------+
```

### Pin Description Table

| Pin | Signal | Description |
|---:|---|---|
| 1 | B3 | B input, most significant bit |
| 2 | I(A<B) | Cascade input: previous-stage less-than |
| 3 | I(A=B) | Cascade input: previous-stage equality |
| 4 | I(A>B) | Cascade input: previous-stage greater-than |
| 5 | O(A>B) | Greater-than output |
| 6 | O(A=B) | Equality output |
| 7 | O(A<B) | Less-than output |
| 8 | GND | Ground |
| 9 | B0 | B input, least significant bit |
| 10 | A0 | A input, least significant bit |
| 11 | B1 | B input |
| 12 | A1 | A input |
| 13 | A2 | A input |
| 14 | B2 | B input |
| 15 | A3 | A input, most significant bit |
| 16 | VCC | Positive supply |

### 4-Bit Comparator Connection Diagram

For a single 4-bit comparison, set the cascade inputs to the initial equality state:

- Pin 2, I(A<B) = 0
- Pin 3, I(A=B) = 1
- Pin 4, I(A>B) = 0

```mermaid
flowchart TB
    subgraph INPUTS["4-bit input connections"]
      A["A3 A2 A1 A0"]
      B["B3 B2 B1 B0"]
    end
    INIT["Pin 2 = 0<br/>Pin 3 = 1<br/>Pin 4 = 0"]
    IC["IC 7485<br/>4-bit Comparator"]
    A --> IC
    B --> IC
    INIT --> IC
    IC --> GT["Pin 5: A > B"]
    IC --> EQ["Pin 6: A = B"]
    IC --> LT["Pin 7: A < B"]
```

### Working Principle

1. Apply the two 4-bit binary numbers to the A and B inputs.
2. Set the cascade inputs to 0, 1 and 0 for an independent comparison.
3. The IC compares the corresponding bits, starting with the most significant bit.
4. The IC activates the appropriate output.
5. Verify the output using the sample comparison table.

---

# PART D – 8-BIT MAGNITUDE COMPARATOR USING TWO 7485 MSI DEVICES

## 🔴 6. 8-Bit Magnitude Comparator

### Theory

An 8-bit magnitude comparator compares two 8-bit binary numbers.

Since one 7485 IC compares only 4 bits, two 7485 ICs are cascaded to compare 8-bit numbers.

- The first 7485 compares the lower four bits.
- The second 7485 compares the upper four bits.
- The comparison outputs of the lower-bit comparator are connected to the cascade inputs of the upper-bit comparator.

The upper four bits have priority because they represent the more significant part of the 8-bit number.

### Block Diagram

```mermaid
flowchart LR
    A["A7 A6 A5 A4"] --> U["7485 – Upper 4 bits"]
    B["B7 B6 B5 B4"] --> U
    ALO["A3 A2 A1 A0"] --> L["7485 – Lower 4 bits"]
    BLO["B3 B2 B1 B0"] --> L
    INIT["Initial cascade state<br/>0, 1, 0"] --> L
    L -- "A<B, A=B, A>B" --> U
    U --> GT["Final A > B"]
    U --> EQ["Final A = B"]
    U --> LT["Final A < B"]
```

### 8-Bit Comparator Truth / Functional Table

An 8-bit comparator has 65,536 possible input pairs (256 values of A × 256 values of B). The following functional table defines the result for every possible pair.

| Condition | A>B | A=B | A<B |
|---|:---:|:---:|:---:|
| A is greater than B | 1 | 0 | 0 |
| A is equal to B | 0 | 1 | 0 |
| A is less than B | 0 | 0 | 1 |

### Sample Verification Table

| A (8-bit) | B (8-bit) | Decimal A | Decimal B | A>B | A=B | A<B |
|:---:|:---:|---:|---:|:---:|:---:|:---:|
| 00000000 | 00000000 | 0 | 0 | 0 | 1 | 0 |
| 00001111 | 00001110 | 15 | 14 | 1 | 0 | 0 |
| 00010000 | 00001111 | 16 | 15 | 1 | 0 | 0 |
| 00101010 | 00101010 | 42 | 42 | 0 | 1 | 0 |
| 01010101 | 01100101 | 85 | 101 | 0 | 0 | 1 |
| 10000000 | 01111111 | 128 | 127 | 1 | 0 | 0 |
| 11111111 | 00000000 | 255 | 0 | 1 | 0 | 0 |
| 00000001 | 11111111 | 1 | 255 | 0 | 0 | 1 |

### 8-Bit Comparator Connection Diagram

Use two 7485 ICs:

**IC 1 – Lower nibble comparator**
- A3–A0 receive A3–A0.
- B3–B0 receive B3–B0.
- Cascade inputs are initialized to 0, 1, 0.

**IC 2 – Upper nibble comparator**
- A3–A0 receive A7–A4.
- B3–B0 receive B7–B4.
- Connect the lower comparator's three outputs to the corresponding cascade inputs of this upper comparator.

```mermaid
flowchart TB
    subgraph LOW["IC 1 – Lower nibble"]
      LA["A3 A2 A1 A0"]
      LB["B3 B2 B1 B0"]
      LINIT["I(A<B)=0<br/>I(A=B)=1<br/>I(A>B)=0"]
      LC["7485 – LOW"]
      LA --> LC
      LB --> LC
      LINIT --> LC
      LGT["O(A>B)"]
      LEQ["O(A=B)"]
      LLT["O(A<B)"]
      LC --> LGT
      LC --> LEQ
      LC --> LLT
    end

    subgraph HIGH["IC 2 – Upper nibble"]
      HA["A7 A6 A5 A4"]
      HB["B7 B6 B5 B4"]
      HC["7485 – HIGH"]
      HA --> HC
      HB --> HC
      HGT["Final A>B"]
      HEQ["Final A=B"]
      HLT["Final A<B"]
      HC --> HGT
      HC --> HEQ
      HC --> HLT
    end

    LGT -->|"to I(A>B)"| HC
    LEQ -->|"to I(A=B)"| HC
    LLT -->|"to I(A<B)"| HC
```

### Cascade Connection Table

| Lower 7485 output pin | Upper 7485 input pin | Signal |
|---:|---:|---|
| 7 – O(A<B) | 2 – I(A<B) | Less-than cascade |
| 6 – O(A=B) | 3 – I(A=B) | Equality cascade |
| 5 – O(A>B) | 4 – I(A>B) | Greater-than cascade |

### 8-Bit Working Principle

1. Apply the lower four bits of A and B to the first 7485.
2. Apply the upper four bits of A and B to the second 7485.
3. Initialize the lower comparator cascade inputs to 0, 1 and 0.
4. Connect the three outputs of the lower comparator to the corresponding cascade inputs of the upper comparator.
5. The upper comparator determines the final result, considering the lower comparison when the upper nibbles are equal.
6. Observe the final A>B, A=B and A<B outputs.

---

## 📌 7. 7485 Pin Reference – Important Notes

- The 7485 is a 4-bit comparator, not an 8-bit comparator by itself.
- A single 7485 implements the 4-bit comparison.
- Two 7485 devices are required for the 8-bit comparison.
- For an independent 4-bit comparison, initialize cascade inputs as I(A<B)=0, I(A=B)=1 and I(A>B)=0.
- For an 8-bit comparison, apply this initial state to the lower-nibble IC only. Cascade its outputs into the upper-nibble IC.
- Do not connect the lower comparator's outputs directly to LEDs if those same outputs are needed as cascade signals; use suitable indicator connections that do not disturb the logic.
- The pinout shown is the standard 16-pin DIP arrangement. Verify the exact package and manufacturer's datasheet before wiring.

## 🔄 8. Overall Experiment Flowchart

```mermaid
flowchart TD
    S(["START"]) --> P{"Select comparator"}
    P -->|"2-bit equality"| EQ2["Compare corresponding bits"]
    P -->|"2-bit magnitude"| MAG2["Generate greater, equal, less"]
    P -->|"4-bit MSI"| C4["Use one 7485"]
    P -->|"8-bit MSI"| C8["Cascade two 7485 ICs"]
    EQ2 --> V["Observe and verify outputs"]
    MAG2 --> V
    C4 --> V
    C8 --> V
    V --> E(["END"])
```

## 🧪 9. Comparison of Implementations

| Feature | 2-bit Equality | 2-bit Magnitude | 4-bit Magnitude | 8-bit Magnitude |
|---|---|---|---|---|
| Implementation | Logic gates | Logic gates | 7485 MSI | Two 7485 MSI |
| Input width | 2 bits each | 2 bits each | 4 bits each | 8 bits each |
| Outputs | A=B | A>B, A=B, A<B | A>B, A=B, A<B | A>B, A=B, A<B |
| Main components | XNOR, AND | XOR/XNOR, NOT, AND, OR | One 7485 | Two 7485 |
| Cascading | Not required | Not required | Initial cascade state | Lower-to-upper cascade |

## 🌍 10. Applications

- Comparing two binary numbers in arithmetic and logic units (ALUs).
- Digital processors and microprocessors.
- Sorting and ranking circuits.
- Address comparison and memory selection.
- Digital control systems.
- Decision-making circuits.
- Data comparison in embedded systems.

## 🏁 11. Result

Thus, the 2-bit equality comparator and 2-bit magnitude comparator were designed using logic gates. The 4-bit magnitude comparator was implemented using one 7485 MSI device, and the 8-bit magnitude comparator was designed using two cascaded 7485 MSI devices.

*Modify this result to state only the circuits actually constructed and tested in the laboratory.*

## 🎓 12. Learning Outcomes

After completing this experiment, the learner will be able to:

- Explain the operation of magnitude comparators.
- Design a 2-bit equality comparator.
- Design a 2-bit comparator with greater-than, equal-to and less-than outputs.
- Understand the pin configuration of the 7485 MSI device.
- Implement a 4-bit magnitude comparator.
- Cascade two 7485 devices to compare 8-bit numbers.
- Interpret comparator truth tables and output conditions.

---

**Experiment 04 – Digital Electronics Laboratory**  
*Designed and documented by Hansika*

### Reference

- Texas Instruments, [SN74LS85 – 4-Bit Magnitude Comparator Datasheet](https://www.ti.com/lit/ds/symlink/sn74ls85.pdf)
