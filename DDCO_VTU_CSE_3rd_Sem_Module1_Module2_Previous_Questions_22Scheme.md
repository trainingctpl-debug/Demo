# DDCO VTU CSE 3rd Semester - Modules 1 & 2
## Previous Year Questions with Answers (2022 Scheme)

---

## MODULE 1: Number Systems and Boolean Algebra

### Previous Year Questions (2021-2023)

---

#### Q1. Convert the following: (i) (4057.06)₈ to decimal (ii) (175.175)₁₀ to octal (8 Marks)

**Answer:**

**(i) (4057.06)₈ to decimal:**

(4057.06)₈ = 4×8³ + 0×8² + 5×8¹ + 7×8⁰ + 0×8⁻¹ + 6×8⁻²
= 4×512 + 0×64 + 5×8 + 7×1 + 0×0.125 + 6×0.015625
= 2048 + 0 + 40 + 7 + 0 + 0.09375
= **(2095.09375)₁₀**

**(ii) (175.175)₁₀ to octal:**

**Integer part (175):**
- 175 ÷ 8 = 21 remainder 7
- 21 ÷ 8 = 2 remainder 5
- 2 ÷ 8 = 0 remainder 2

Reading remainders from bottom to top: (257)₈

**Fractional part (0.175):**
- 0.175 × 8 = 1.4 → 1
- 0.4 × 8 = 3.2 → 3
- 0.2 × 8 = 1.6 → 1
- 0.6 × 8 = 4.8 → 4

Result: (175.175)₁₀ = **(257.1314)₈**

---

#### Q2. Explain Binary Coded Decimal (BCD) code with examples. Convert (185)₁₀ to BCD. (6 Marks)

**Answer:**

**Binary Coded Decimal (BCD):**
- BCD is a class of binary encodings where each decimal digit is represented by a fixed number of binary digits (usually 4 bits)
- Also known as 8421 code
- Each decimal digit (0-9) is represented by its 4-bit binary equivalent

**BCD Code Table:**
```
Decimal  |  BCD Code
---------|----------
   0     |   0000
   1     |   0001
   2     |   0010
   3     |   0011
   4     |   0100
   5     |   0101
   6     |   0110
   7     |   0111
   8     |   1000
   9     |   1001
```

**Conversion of (185)₁₀ to BCD:**

- 1 → 0001
- 8 → 1000
- 5 → 0101

**(185)₁₀ = 0001 1000 0101 (BCD)**

**Advantages:**
1. Easy conversion between decimal and BCD
2. Simpler for decimal arithmetic operations
3. Reduced encoding errors

**Disadvantages:**
1. Inefficient use of storage (6 unused combinations per digit)
2. More complex arithmetic circuits

---

#### Q3. What is Gray code? Convert (1011)₂ to Gray code and (1101) Gray to binary. (8 Marks)

**Answer:**

**Gray Code:**
- Also called Reflected Binary Code
- Binary numeral system where two successive values differ in only one bit
- Minimizes errors in digital communication
- Widely used in Karnaugh maps and error correction

**Binary to Gray Code Conversion:**

**Rule:**
- MSB of Gray code = MSB of Binary code
- Remaining bits: XOR current binary bit with previous binary bit

**Converting (1011)₂ to Gray:**

```
Binary:  1  0  1  1
         ↓  ⊕  ⊕  ⊕
Gray:    1  1  1  0
```

- G₃ = B₃ = 1
- G₂ = B₃ ⊕ B₂ = 1 ⊕ 0 = 1
- G₁ = B₂ ⊕ B₁ = 0 ⊕ 1 = 1
- G₀ = B₁ ⊕ B₀ = 1 ⊕ 1 = 0

**Result: (1011)₂ = (1110) Gray**

**Gray to Binary Code Conversion:**

**Rule:**
- MSB of Binary = MSB of Gray code
- Remaining bits: XOR current gray bit with previous binary bit

**Converting (1101) Gray to Binary:**

```
Gray:    1  1  0  1
         ↓  ⊕  ⊕  ⊕
Binary:  1  0  0  1
```

- B₃ = G₃ = 1
- B₂ = B₃ ⊕ G₂ = 1 ⊕ 1 = 0
- B₁ = B₂ ⊕ G₁ = 0 ⊕ 0 = 0
- B₀ = B₁ ⊕ G₀ = 0 ⊕ 1 = 1

**Result: (1101) Gray = (1001)₂**

---

#### Q4. Perform the following using 2's complement: (i) 45 - 28 (ii) -45 + 28 (8 Marks)

**Answer:**

**(i) 45 - 28 using 2's complement:**

Step 1: Convert to binary (using 8 bits)
- 45 = 00101101
- 28 = 00011100

Step 2: Find 2's complement of 28
- 1's complement of 28 = 11100011
- Add 1: 11100011 + 1 = 11100100

Step 3: Add 45 + (-28)
```
  00101101  (45)
+ 11100100  (-28)
-----------
1 00010001  (Carry is discarded)
```

Step 4: Result = 00010001 = **(17)₁₀**

Verification: 45 - 28 = 17 ✓

**(ii) -45 + 28 using 2's complement:**

Step 1: Convert to binary (using 8 bits)
- 45 = 00101101
- 28 = 00011100

Step 2: Find 2's complement of 45
- 1's complement of 45 = 11010010
- Add 1: 11010010 + 1 = 11010011 (This is -45)

Step 3: Add -45 + 28
```
  11010011  (-45)
+ 00011100  (28)
-----------
  11110000  (No carry)
```

Step 4: Since MSB = 1, result is negative. Find magnitude:
- 1's complement: 00001111
- Add 1: 00010000 = 16

Result = **-(17)₁₀**

Verification: -45 + 28 = -17 ✓

---

#### Q5. State and prove De Morgan's theorems. (8 Marks)

**Answer:**

**De Morgan's Theorems:**

De Morgan's theorems are two fundamental transformation laws in Boolean algebra:

**Theorem 1:** (A + B)' = A' · B'

The complement of a sum equals the product of the complements.

**Theorem 2:** (A · B)' = A' + B'

The complement of a product equals the sum of the complements.

**Proof of Theorem 1: (A + B)' = A' · B'**

Using Truth Table:

```
 A  |  B  | A+B | (A+B)' | A' | B' | A'·B'
----|-----|-----|--------|----|----|------
 0  |  0  |  0  |   1    | 1  | 1  |  1
 0  |  1  |  1  |   0    | 1  | 0  |  0
 1  |  0  |  1  |   0    | 0  | 1  |  0
 1  |  1  |  1  |   0    | 0  | 0  |  0
```

Since columns (A+B)' and A'·B' are identical, the theorem is proved.

**Proof of Theorem 2: (A · B)' = A' + B'**

Using Truth Table:

```
 A  |  B  | A·B | (A·B)' | A' | B' | A'+B'
----|-----|-----|--------|----|----|------
 0  |  0  |  0  |   1    | 1  | 1  |  1
 0  |  1  |  0  |   1    | 1  | 0  |  1
 1  |  0  |  0  |   1    | 0  | 1  |  1
 1  |  1  |  1  |   0    | 0  | 0  |  0
```

Since columns (A·B)' and A'+B' are identical, the theorem is proved.

**General Forms:**

For n variables:
- (A₁ + A₂ + ... + Aₙ)' = A₁' · A₂' · ... · Aₙ'
- (A₁ · A₂ · ... · Aₙ)' = A₁' + A₂' + ... + Aₙ'

**Applications:**
1. Simplifying Boolean expressions
2. Converting NAND to NOR and vice versa
3. Implementing logic gates using universal gates

---

#### Q6. Simplify the following Boolean function using Boolean algebra: F = A'B'C + A'BC + AB'C + ABC (10 Marks)

**Answer:**

F = A'B'C + A'BC + AB'C + ABC

**Step 1:** Group terms with common factors

F = A'C(B' + B) + AC(B' + B)

**Step 2:** Apply law: B + B' = 1

F = A'C(1) + AC(1)

F = A'C + AC

**Step 3:** Factor out C

F = C(A' + A)

**Step 4:** Apply law: A + A' = 1

**F = C**

**Verification using Truth Table:**

```
 A | B | C | A'B'C | A'BC | AB'C | ABC | Original F | Simplified F(=C)
---|---|---|-------|------|------|-----|------------|------------------
 0 | 0 | 0 |   0   |  0   |  0   |  0  |     0      |       0
 0 | 0 | 1 |   1   |  0   |  0   |  0  |     1      |       1
 0 | 1 | 0 |   0   |  0   |  0   |  0  |     0      |       0
 0 | 1 | 1 |   0   |  1   |  0   |  0  |     1      |       1
 1 | 0 | 0 |   0   |  0   |  0   |  0  |     0      |       0
 1 | 0 | 1 |   0   |  0   |  1   |  0  |     1      |       1
 1 | 1 | 0 |   0   |  0   |  0   |  0  |     0      |       0
 1 | 1 | 1 |   0   |  0   |  0   |  1  |     1      |       1
```

The simplified function F = C is verified.

---

#### Q7. Simplify using K-map: F(A,B,C,D) = Σm(0,1,2,5,8,9,10) (10 Marks)

**Answer:**

**4-Variable K-map for F(A,B,C,D) = Σm(0,1,2,5,8,9,10)**

```
       CD
AB    00  01  11  10
    ┌───┬───┬───┬───┐
00  │ 1 │ 0 │ 0 │ 1 │  (0,1,2,3)
    ├───┼───┼───┼───┤
01  │ 0 │ 1 │ 0 │ 0 │  (4,5,6,7)
    ├───┼───┼───┼───┤
11  │ 0 │ 0 │ 0 │ 0 │  (12,13,14,15)
    ├───┼───┼───┼───┤
10  │ 1 │ 0 │ 0 │ 1 │  (8,9,10,11)
    └───┴───┴───┴───┘
```

**Placing 1's for minterms:**
- m0 (0000): AB=00, CD=00 ✓
- m1 (0001): AB=00, CD=01 ✗ (actually CD=00 for row)

Let me redraw correctly:

```
       CD
AB    00  01  11  10
    ┌───┬───┬───┬───┐
00  │ 1 │ 1 │ 0 │ 1 │  m0, m1, m2
    ├───┼───┼───┼───┤
01  │ 0 │ 1 │ 0 │ 0 │  m5
    ├───┼───┼───┼───┤
11  │ 0 │ 0 │ 0 │ 0 │
    ├───┼───┼───┼───┤
10  │ 1 │ 1 │ 0 │ 1 │  m8, m9, m10
    └───┴───┴───┴───┘
```

**Grouping:**

**Group 1 (Quad):** m0, m1, m8, m9 (covers 00-00, 00-01, 10-00, 10-01)
- Variables that don't change: B'D'
- Term: **B'D'**

**Group 2 (Pair):** m0, m2 (covers 00-00, 00-10)
- Variables that don't change: A'B'C'
- Term: **A'B'C'**

**Group 3 (Pair):** m8, m10 (covers 10-00, 10-10)
- Variables that don't change: AB'C'
- Term: **AB'C'**

**Group 4 (Single):** m5 (covers 01-01)
- Term: **A'BC'D**

**Optimized grouping:**

**Group 1:** m0, m1, m8, m9 → **B'D'** (quad)
**Group 2:** m0, m2, m8, m10 → **B'C'** (quad)
**Group 3:** m5 → **A'BC'D** (isolated)

**Simplified Expression:**

**F = B'D' + B'C' + A'BC'D**

Or further simplified:

**F = B'(C' + D') + A'BC'D**

The most minimal SOP form is: **F = B'D' + B'C' + A'BC'D**

---

#### Q8. Explain the operation of a Half Adder and Full Adder with truth tables and logic diagrams. (10 Marks)

**Answer:**

### **HALF ADDER**

A half adder is a combinational circuit that adds two binary digits and produces a sum and a carry output.

**Truth Table:**
```
 A  |  B  | Sum(S) | Carry(C)
----|-----|--------|----------
 0  |  0  |   0    |    0
 0  |  1  |   1    |    0
 1  |  0  |   1    |    0
 1  |  1  |   0    |    1
```

**Boolean Expressions:**
- Sum (S) = A ⊕ B (A XOR B)
- Carry (C) = A · B (A AND B)

**Logic Diagram:**
```
      A ──────┬─────────── XOR ───── Sum (S)
              │
      B ──────┼──────┘
              │
              └──────────── AND ───── Carry (C)
              │
      B ──────┘
```

**Limitation:** Cannot add carry from previous stage.

---

### **FULL ADDER**

A full adder adds three binary digits (two significant bits and a carry from previous addition) and produces a sum and a carry output.

**Truth Table:**
```
 A  |  B  | Cin | Sum(S) | Cout
----|-----|-----|--------|------
 0  |  0  |  0  |   0    |  0
 0  |  0  |  1  |   1    |  0
 0  |  1  |  0  |   1    |  0
 0  |  1  |  1  |   0    |  1
 1  |  0  |  0  |   1    |  0
 1  |  0  |  1  |   0    |  1
 1  |  1  |  0  |   0    |  1
 1  |  1  |  1  |   1    |  1
```

**Boolean Expressions:**
- Sum (S) = A ⊕ B ⊕ Cin
- Carry (Cout) = AB + BCin + ACin = AB + Cin(A ⊕ B)

**Logic Diagram (Using Half Adders):**
```
      A ──────┐
              ├── Half Adder 1 ── S1 ───┐
      B ──────┘                  C1     │
                                  │     ├── Half Adder 2 ── Sum (S)
      Cin ────────────────────────┼─────┘            C2
                                  │                   │
                                  │                   │
                                  └───── OR ──────────┘── Cout
```

**Applications:**
- Multi-bit binary addition
- Arithmetic Logic Units (ALU)
- Digital calculators and computers

---

## MODULE 2: Combinational Logic Circuits

### Previous Year Questions (2021-2023)

---

#### Q9. Explain 4:1 Multiplexer with logic diagram, truth table and Boolean expression. (10 Marks)

**Answer:**

### **4:1 MULTIPLEXER (MUX)**

A multiplexer is a combinational circuit that selects one of many input signals and forwards it to a single output line.

**Components:**
- 4 data inputs: I₀, I₁, I₂, I₃
- 2 select lines: S₁, S₀
- 1 output: Y
- Enable line (optional): E

**Truth Table:**
```
 S₁ | S₀ |  Y
----|----|---------
 0  | 0  |  I₀
 0  | 1  |  I₁
 1  | 0  |  I₂
 1  | 1  |  I₃
```

**Detailed Truth Table with Enable:**
```
 E  | S₁ | S₀ |  Y
----|----|----|--------
 0  | X  | X  |  0
 1  | 0  | 0  |  I₀
 1  | 0  | 1  |  I₁
 1  | 1  | 0  |  I₂
 1  | 1  | 1  |  I₃
```

**Boolean Expression:**

Y = S₁'S₀'I₀ + S₁'S₀I₁ + S₁S₀'I₂ + S₁S₀I₃

With Enable:
Y = E(S₁'S₀'I₀ + S₁'S₀I₁ + S₁S₀'I₂ + S₁S₀I₃)

**Logic Diagram:**
```
      I₀ ────────────────┐
      I₁ ────────────┐   │
      I₂ ────────┐   │   │
      I₃ ────┐   │   │   │
             │   │   │   │
      S₁ ────┼───┼───┼───┼── (Control Lines)
      S₀ ────┼───┼───┼───┼── (Control Lines)
             │   │   │   │
           [AND][AND][AND][AND]
             │   │   │   │
             └───┴───┴───┴──── OR Gate ──── Y
```

**Detailed Circuit:**
```
                    ┌─────┐
      I₀ ──────────┤     │
      S₁' ─────────┤ AND │─┐
      S₀' ─────────┤     │ │
                    └─────┘ │
                    ┌─────┐ │
      I₁ ──────────┤     │ │
      S₁' ─────────┤ AND │─┤
      S₀ ──────────┤     │ │   ┌─────┐
                    └─────┘ ├──┤     │
                    ┌─────┐ │  │ OR  │──── Y
      I₂ ──────────┤     │ ├──┤     │
      S₁ ──────────┤ AND │─┤  └─────┘
      S₀' ─────────┤     │ │
                    └─────┘ │
                    ┌─────┐ │
      I₃ ──────────┤     │ │
      S₁ ──────────┤ AND │─┘
      S₀ ──────────┤     │
                    └─────┘
```

**Applications:**
1. Data routing and selection
2. Function generators
3. Parallel to serial conversion
4. Logic function implementation
5. Communication systems

**Advantages:**
1. Reduces number of wires/connections
2. Simplifies circuit design
3. Cost-effective for data transmission

---

#### Q10. Explain 3:8 Decoder with truth table and logic diagram. Show how it can be used to implement Boolean functions. (10 Marks)

**Answer:**

### **3:8 DECODER**

A decoder is a combinational circuit that converts binary information from n input lines to a maximum of 2ⁿ unique output lines.

**Components:**
- 3 input lines: A, B, C
- 8 output lines: D₀, D₁, D₂, ..., D₇
- Enable input: E (optional)

**Truth Table:**
```
 E  | A | B | C | D₀ | D₁ | D₂ | D₃ | D₄ | D₅ | D₆ | D₇
----|---|---|---|----|----|----|----|----|----|----|----|
 0  | X | X | X | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0
 1  | 0 | 0 | 0 | 1  | 0  | 0  | 0  | 0  | 0  | 0  | 0
 1  | 0 | 0 | 1 | 0  | 1  | 0  | 0  | 0  | 0  | 0  | 0
 1  | 0 | 1 | 0 | 0  | 0  | 1  | 0  | 0  | 0  | 0  | 0
 1  | 0 | 1 | 1 | 0  | 0  | 0  | 1  | 0  | 0  | 0  | 0
 1  | 1 | 0 | 0 | 0  | 0  | 0  | 0  | 1  | 0  | 0  | 0
 1  | 1 | 0 | 1 | 0  | 0  | 0  | 0  | 0  | 1  | 0  | 0
 1  | 1 | 1 | 0 | 0  | 0  | 0  | 0  | 0  | 0  | 1  | 0
 1  | 1 | 1 | 1 | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 1
```

**Boolean Expressions:**
- D₀ = E·A'B'C' (minterm m₀)
- D₁ = E·A'B'C  (minterm m₁)
- D₂ = E·A'BC'  (minterm m₂)
- D₃ = E·A'BC   (minterm m₃)
- D₄ = E·AB'C'  (minterm m₄)
- D₅ = E·AB'C   (minterm m₅)
- D₆ = E·ABC'   (minterm m₆)
- D₇ = E·ABC    (minterm m₇)

**Logic Diagram:**
```
      A ──┬──┬──┬──┬──[NOT]──┬──┬──┬──
          │  │  │  │          │  │  │  │
      B ──┼──┼──[NOT]──┬──────┼──┼──┼──
          │  │          │      │  │  │  │
      C ──┼──[NOT]──┬───┼──────┼──┼──┼──
          │          │   │      │  │  │  │
          │          │   │      │  │  │  │
      E ──┼──────────┼───┼──────┼──┼──┼──
          │          │   │      │  │  │  │
          └── AND ───┴───┴──────┘  │  │  │── D₀ (A'B'C')
          └── AND ──────────────────┴──┘  │── D₁ (A'B'C)
          └── AND ────────────────────────┴── D₂ (A'BC')
                        ... (similar for D₃-D₇)
```

**Implementing Boolean Functions using 3:8 Decoder:**

**Example:** Implement F(A,B,C) = Σm(1,3,5,7)

**Solution:**

Since each decoder output represents a minterm, we can implement any Boolean function by ORing the appropriate outputs.

F(A,B,C) = Σm(1,3,5,7) = D₁ + D₃ + D₅ + D₇

**Circuit:**
```
      A ───┐
      B ───┤ 3:8     D₀
      C ───┤Decoder  D₁ ──┐
      E ───┘         D₂   │
                     D₃ ──┤
                     D₄   ├─── OR Gate ──── F
                     D₅ ──┤
                     D₆   │
                     D₇ ──┘
```

**Another Example:** F(A,B,C) = Σm(0,2,4,6)

This can be simplified as F = C' (all even minterms)

Using decoder: F = D₀ + D₂ + D₄ + D₆

**Applications:**
1. Memory address decoding
2. Instruction decoding in CPUs
3. Data demultiplexing
4. BCD to 7-segment display conversion
5. Implementing Boolean functions

**Advantages:**
1. Directly generates all minterms
2. Easy implementation of Boolean functions
3. Regular structure
4. Expandable to larger decoders

---

#### Q11. Design a BCD to 7-segment decoder. (10 Marks)

**Answer:**

### **BCD TO 7-SEGMENT DECODER**

**Introduction:**
A 7-segment display is used to display decimal digits 0-9. It consists of 7 LED segments (a, b, c, d, e, f, g) arranged in a figure-8 pattern.

**7-Segment Display Layout:**
```
      a
    ┌───┐
  f │   │ b
    ├─g─┤
  e │   │ c
    └───┘
      d
```

**Segment Naming:**
- a: top
- b: top-right
- c: bottom-right
- d: bottom
- e: bottom-left
- f: top-left
- g: middle

**Truth Table:**

```
BCD Input        |      7-Segment Output
D | C | B | A    | a | b | c | d | e | f | g | Display
--|---|---|------|---|---|---|---|---|---|---|--------
0 | 0 | 0 | 0    | 1 | 1 | 1 | 1 | 1 | 1 | 0 |   0
0 | 0 | 0 | 1    | 0 | 1 | 1 | 0 | 0 | 0 | 0 |   1
0 | 0 | 1 | 0    | 1 | 1 | 0 | 1 | 1 | 0 | 1 |   2
0 | 0 | 1 | 1    | 1 | 1 | 1 | 1 | 0 | 0 | 1 |   3
0 | 1 | 0 | 0    | 0 | 1 | 1 | 0 | 0 | 1 | 1 |   4
0 | 1 | 0 | 1    | 1 | 0 | 1 | 1 | 0 | 1 | 1 |   5
0 | 1 | 1 | 0    | 1 | 0 | 1 | 1 | 1 | 1 | 1 |   6
0 | 1 | 1 | 1    | 1 | 1 | 1 | 0 | 0 | 0 | 0 |   7
1 | 0 | 0 | 0    | 1 | 1 | 1 | 1 | 1 | 1 | 1 |   8
1 | 0 | 0 | 1    | 1 | 1 | 1 | 1 | 0 | 1 | 1 |   9
```

For inputs 10-15 (invalid BCD): Don't care conditions (X)

**K-Map Simplification for each segment:**

**Segment a:** a = D + B + A'C' + AC

**K-Map for 'a':**
```
      CD
AB    00  01  11  10
    ┌───┬───┬───┬───┐
00  │ 1 │ 0 │ 1 │ 1 │
    ├───┼───┼───┼───┤
01  │ 0 │ 1 │ 1 │ 1 │
    ├───┼───┼───┼───┤
11  │ X │ X │ X │ X │
    ├───┼───┼───┼───┤
10  │ 1 │ 1 │ X │ X │
    └───┴───┴───┴───┘
```

**Segment b:** b = C' + A'B' + AB

**K-Map for 'b':**
```
      CD
AB    00  01  11  10
    ┌───┬───┬───┬───┐
00  │ 1 │ 1 │ 1 │ 1 │
    ├───┼───┼───┼───┤
01  │ 1 │ 0 │ 1 │ 0 │
    ├───┼───┼───┼───┤
11  │ X │ X │ X │ X │
    ├───┼───┼───┼───┤
10  │ 1 │ 1 │ X │ X │
    └───┴───┴───┴───┘
```

**Segment c:** c = B + A' + C

**K-Map for 'c':**
```
      CD
AB    00  01  11  10
    ┌───┬───┬───┬───┐
00  │ 1 │ 1 │ 1 │ 0 │
    ├───┼───┼───┼───┤
01  │ 1 │ 1 │ 1 │ 1 │
    ├───┼───┼───┼───┤
11  │ X │ X │ X │ X │
    ├───┼───┼───┼───┤
10  │ 1 │ 1 │ X │ X │
    └───┴───┴───┴───┘
```

**Segment d:** d = A'C' + A'B + BC'+ AB'C

**Segment e:** e = A'C' + BC'

**Segment f:** f = D + A'B' + CA' + BC'

**Segment g:** g = D + A'B + AB' + BC'

**Simplified Boolean Expressions:**

- **a = D + B + AC + A'C'**
- **b = C' + A'B' + AB**
- **c = B + A' + C**
- **d = A'C' + BC' + A'B + AB'C**
- **e = A'C' + BC'**
- **f = D + BC' + A'B' + A'C**
- **g = D + BC' + A'B + AB'**

**Logic Implementation:**

Each segment output requires:
- AND gates for product terms
- OR gates for sum of products
- NOT gates for complements

**Block Diagram:**
```
      D ───┐
      C ───┤ BCD to      a ──── to segment a
      B ───┤ 7-Segment   b ──── to segment b
      A ───┘ Decoder     c ──── to segment c
                         d ──── to segment d
                         e ──── to segment e
                         f ──── to segment f
                         g ──── to segment g
```

**Applications:**
1. Digital clocks
2. Calculator displays
3. Measuring instruments
4. Electronic scoreboards
5. Digital meters

**Common ICs:**
- 7447: BCD to 7-segment decoder/driver (common anode)
- 7448: BCD to 7-segment decoder/driver (common cathode)

---

#### Q12. Explain 8:1 Multiplexer. Show how to implement the function F(A,B,C) = Σm(1,3,5,6) using 8:1 MUX. (10 Marks)

**Answer:**

### **8:1 MULTIPLEXER**

**Description:**
An 8:1 multiplexer selects one of 8 input lines and forwards it to the output based on 3 select lines.

**Components:**
- 8 data inputs: I₀, I₁, I₂, I₃, I₄, I₅, I₆, I₇
- 3 select lines: S₂, S₁, S₀
- 1 output: Y
- Enable: E

**Truth Table:**
```
S₂ | S₁ | S₀ |  Y
---|----|----|-----
 0 | 0  | 0  |  I₀
 0 | 0  | 1  |  I₁
 0 | 1  | 0  |  I₂
 0 | 1  | 1  |  I₃
 1 | 0  | 0  |  I₄
 1 | 0  | 1  |  I₅
 1 | 1  | 0  |  I₆
 1 | 1  | 1  |  I₇
```

**Boolean Expression:**

Y = S₂'S₁'S₀'I₀ + S₂'S₁'S₀I₁ + S₂'S₁S₀'I₂ + S₂'S₁S₀I₃
    + S₂S₁'S₀'I₄ + S₂S₁'S₀I₅ + S₂S₁S₀'I₆ + S₂S₁S₀I₇

**Block Diagram:**
```
      I₀ ──┐
      I₁ ──┤
      I₂ ──┤
      I₃ ──┤
      I₄ ──┤  8:1
      I₅ ──┤  MUX   ──── Y
      I₆ ──┤
      I₇ ──┤
           │
      S₂ ──┼── Select Lines
      S₁ ──┤
      S₀ ──┘
```

---

### **Implementing F(A,B,C) = Σm(1,3,5,6) using 8:1 MUX**

**Method:** Connect the function variables to select lines and determine appropriate input values.

**Step 1:** Identify the minterms
- Minterms: m₁, m₃, m₅, m₆
- Function is 1 for: (001), (011), (101), (110)

**Step 2:** Create truth table
```
 A | B | C | F  | Minterm
---|---|---|----|---------
 0 | 0 | 0 | 0  |   m₀
 0 | 0 | 1 | 1  |   m₁  ✓
 0 | 1 | 0 | 0  |   m₂
 0 | 1 | 1 | 1  |   m₃  ✓
 1 | 0 | 0 | 0  |   m₄
 1 | 0 | 1 | 1  |   m₅  ✓
 1 | 1 | 0 | 1  |   m₆  ✓
 1 | 1 | 1 | 0  |   m₇
```

**Step 3:** Connect variables to select lines
- S₂ = A
- S₁ = B
- S₀ = C

**Step 4:** Determine MUX inputs

For each combination of select lines, the output should match F:

- I₀ = 0 (when ABC=000, F=0)
- I₁ = 1 (when ABC=001, F=1)
- I₂ = 0 (when ABC=010, F=0)
- I₃ = 1 (when ABC=011, F=1)
- I₄ = 0 (when ABC=100, F=0)
- I₅ = 1 (when ABC=101, F=1)
- I₆ = 1 (when ABC=110, F=1)
- I₇ = 0 (when ABC=111, F=0)

**Implementation:**
```
      0 ──I₀
      1 ──I₁
      0 ──I₂
      1 ──I₃
      0 ──I₄    8:1
      1 ──I₅    MUX   ──── F(A,B,C)
      1 ──I₆
      0 ──I₇

      A ──S₂
      B ──S₁
      C ──S₀
```

**Verification:**
- When ABC = 001: S₂S₁S₀ = 001 → selects I₁ = 1 → F = 1 ✓
- When ABC = 011: S₂S₁S₀ = 011 → selects I₃ = 1 → F = 1 ✓
- When ABC = 101: S₂S₁S₀ = 101 → selects I₅ = 1 → F = 1 ✓
- When ABC = 110: S₂S₁S₀ = 110 → selects I₆ = 1 → F = 1 ✓

**Alternative Method (Using n-1 variables):**

Use only 2 variables (A, B) as select lines and C as input:

Create reduced truth table:
```
 A | B | I(input based on C)
---|---|--------------------
 0 | 0 | 0·C' + 1·C = C
 0 | 1 | 0·C' + 1·C = C
 1 | 0 | 0·C' + 1·C = C
 1 | 1 | 1·C' + 0·C = C'
```

**Implementation using 4:1 MUX:**
```
      C ──I₀
      C ──I₁    4:1
      C ──I₂    MUX   ──── F(A,B,C)
     C'──I₃

      A ──S₁
      B ──S₀
```

This uses a 4:1 MUX instead of 8:1, demonstrating design optimization.

---

#### Q13. Design a 4-bit magnitude comparator. (10 Marks)

**Answer:**

### **4-BIT MAGNITUDE COMPARATOR**

**Introduction:**
A magnitude comparator is a combinational circuit that compares two binary numbers and determines their relative magnitude.

**Inputs:**
- Two 4-bit numbers: A = A₃A₂A₁A₀ and B = B₃B₂B₁B₀

**Outputs:**
- A > B (output = 1 when A is greater than B)
- A = B (output = 1 when A equals B)
- A < B (output = 1 when A is less than B)

**Design Approach:**

**1. Bit-by-bit comparison starting from MSB:**

For A > B to be true:
- A₃ > B₃, OR
- A₃ = B₃ AND A₂ > B₂, OR
- A₃ = B₃ AND A₂ = B₂ AND A₁ > B₁, OR
- A₃ = B₃ AND A₂ = B₂ AND A₁ = B₁ AND A₀ > B₀

**2. Define helper functions:**

For each bit position:
- xᵢ = 1 when Aᵢ = Bᵢ (using XNOR)
- xᵢ = (Aᵢ ⊙ Bᵢ) = Aᵢ'Bᵢ' + AᵢBᵢ

**Boolean Expressions:**

**Equality (A = B):**
```
A = B: (A₃ ⊙ B₃)(A₂ ⊙ B₂)(A₁ ⊙ B₁)(A₀ ⊙ B₀)
```

Using XNOR gates:
```
A = B: x₃·x₂·x₁·x₀

where xᵢ = (Aᵢ ⊙ Bᵢ)
```

**A greater than B (A > B):**
```
A > B = A₃B₃' + x₃A₂B₂' + x₃x₂A₁B₁' + x₃x₂x₁A₀B₀'

where:
- x₃ = A₃ ⊙ B₃
- x₂ = A₂ ⊙ B₂
- x₁ = A₁ ⊙ B₁
- x₀ = A₀ ⊙ B₀
```

**A less than B (A < B):**
```
A < B = A₃'B₃ + x₃A₂'B₂ + x₃x₂A₁'B₁ + x₃x₂x₁A₀'B₀
```

**Logic Circuit Components:**

**Equality Circuit:**
```
A₃ ──┐
     ├─ XNOR ── x₃ ──┐
B₃ ──┘                │
                      │
A₂ ──┐                │
     ├─ XNOR ── x₂ ──┤
B₂ ──┘                ├─ AND ── (A=B)
                      │
A₁ ──┐                │
     ├─ XNOR ── x₁ ──┤
B₁ ──┘                │
                      │
A₀ ──┐                │
     ├─ XNOR ── x₀ ──┘
B₀ ──┘
```

**A > B Circuit:**
```
Stage 3: A₃B₃' ─────────────────────────────┐
                                             │
Stage 2: x₃·A₂B₂' ──────────────────────────┤
                                             │
Stage 1: x₃·x₂·A₁B₁' ───────────────────────┤── OR ── (A>B)
                                             │
Stage 0: x₃·x₂·x₁·A₀B₀' ────────────────────┘
```

**Complete 4-bit Comparator Block Diagram:**
```
       A₃ A₂ A₁ A₀
       │  │  │  │
       ↓  ↓  ↓  ↓
      ┌──────────────┐
      │              │
      │   4-bit      │  ───── A > B
B₃ ──→│  Magnitude   │
B₂ ──→│  Comparator  │  ───── A = B
B₁ ──→│              │
B₀ ──→│              │  ───── A < B
      └──────────────┘
```

**Truth Table (Sample):**
```
 A₃A₂A₁A₀ | B₃B₂B₁B₀ | A>B | A=B | A<B
----------|----------|-----|-----|-----
   0000   |   0000   |  0  |  1  |  0
   0001   |   0000   |  1  |  0  |  0
   0000   |   0001   |  0  |  0  |  1
   0101   |   0011   |  1  |  0  |  0
   1111   |   1111   |  0  |  1  |  0
   1010   |   1100   |  0  |  0  |  1
```

**Cascading for larger comparators:**

For 8-bit or larger comparisons, cascade 4-bit comparators:
- Use cascade inputs: (A>B)ᵢₙ, (A=B)ᵢₙ, (A<B)ᵢₙ
- Connect MSB comparator outputs to LSB comparator inputs

**Applications:**
1. Arithmetic operations in CPUs
2. Control systems
3. Sorting algorithms in hardware
4. ADC/DAC circuits
5. Microprocessor interfacing

**Common IC:**
- 7485: 4-bit magnitude comparator with cascade inputs

---

#### Q14. What is a demultiplexer? Explain 1:4 DEMUX with truth table and logic diagram. (8 Marks)

**Answer:**

### **DEMULTIPLEXER (DEMUX)**

**Definition:**
A demultiplexer is a combinational circuit that takes a single input and routes it to one of several output lines based on select line values. It performs the reverse operation of a multiplexer.

**Key Characteristics:**
- One data input (D)
- Multiple outputs
- Select lines to choose which output receives the input
- Also called data distributor

---

### **1:4 DEMULTIPLEXER**

**Components:**
- 1 data input: D
- 2 select lines: S₁, S₀
- 4 outputs: Y₀, Y₁, Y₂, Y₃
- Enable input: E (optional)

**Truth Table:**
```
 E | S₁ | S₀ | Y₀ | Y₁ | Y₂ | Y₃ | Description
---|----|----|----|----|----|----|-------------
 0 | X  | X  | 0  | 0  | 0  | 0  | Disabled
 1 | 0  | 0  | D  | 0  | 0  | 0  | D to Y₀
 1 | 0  | 1  | 0  | D  | 0  | 0  | D to Y₁
 1 | 1  | 0  | 0  | 0  | D  | 0  | D to Y₂
 1 | 1  | 1  | 0  | 0  | 0  | D  | D to Y₃
```

**Detailed Truth Table (with E=1):**
```
 S₁ | S₀ | D | Y₀ | Y₁ | Y₂ | Y₃
----|----|---|----|----|----|----|
 0  | 0  | 0 | 0  | 0  | 0  | 0
 0  | 0  | 1 | 1  | 0  | 0  | 0
 0  | 1  | 0 | 0  | 0  | 0  | 0
 0  | 1  | 1 | 0  | 1  | 0  | 0
 1  | 0  | 0 | 0  | 0  | 0  | 0
 1  | 0  | 1 | 0  | 0  | 1  | 0
 1  | 1  | 0 | 0  | 0  | 0  | 0
 1  | 1  | 1 | 0  | 0  | 0  | 1
```

**Boolean Expressions:**

- Y₀ = E·S₁'·S₀'·D
- Y₁ = E·S₁'·S₀·D
- Y₂ = E·S₁·S₀'·D
- Y₃ = E·S₁·S₀·D

**Logic Diagram:**
```
                  ┌─────┐
      S₁' ────────┤     │
      S₀' ────────┤ AND │─── Y₀
      D ──────────┤     │
      E ──────────┤     │
                  └─────┘

                  ┌─────┐
      S₁' ────────┤     │
      S₀ ─────────┤ AND │─── Y₁
      D ──────────┤     │
      E ──────────┤     │
                  └─────┘

                  ┌─────┐
      S₁ ─────────┤     │
      S₀' ────────┤ AND │─── Y₂
      D ──────────┤     │
      E ──────────┤     │
                  └─────┘

                  ┌─────┐
      S₁ ─────────┤     │
      S₀ ─────────┤ AND │─── Y₃
      D ──────────┤     │
      E ──────────┤     │
                  └─────┘
```

**Block Diagram:**
```
                ┌──────────────┐
      D ───────→│              │───→ Y₀
                │    1:4       │───→ Y₁
      S₁ ──────→│    DEMUX     │───→ Y₂
      S₀ ──────→│              │───→ Y₃
      E ───────→│              │
                └──────────────┘
```

**Alternate Representation (using Decoder):**
```
      S₁ ──┐
           ├── 2:4 Decoder ──┬── AND ──┬── Y₀
      S₀ ──┘                 │         │
                             ├── AND ──┼── Y₁
                             │         │
      D ────────────────────┼─────────┼── Y₂
                             │         │
      E ────────────────────┴── AND ──┴── Y₃
```

**Working Principle:**

1. Select lines (S₁, S₀) determine which output is active
2. When enabled (E=1), the input D appears at the selected output
3. All other outputs remain at logic 0
4. When disabled (E=0), all outputs are 0

**Example:**
- If S₁S₀ = 10 and D = 1:
  - Y₀ = 0
  - Y₁ = 0
  - Y₂ = 1 (selected output)
  - Y₃ = 0

**Applications:**

1. **Serial to Parallel Conversion:** Converting serial data stream to parallel format
2. **Data Routing:** Directing data to different destinations
3. **Memory Address Decoding:** Selecting memory chips
4. **Communication Systems:** Distributing signals to multiple channels
5. **ALU Design:** Routing results to different registers

**Comparison: MUX vs DEMUX**

```
Multiplexer:        Demultiplexer:
Many → One          One → Many
Data selector       Data distributor
```

**Extension to larger DEMUX:**
- 1:8 DEMUX needs 3 select lines
- 1:16 DEMUX needs 4 select lines
- General: 1:2ⁿ DEMUX needs n select lines

---

#### Q15. Design a full subtractor circuit with truth table and logic diagram. (8 Marks)

**Answer:**

### **FULL SUBTRACTOR**

**Definition:**
A full subtractor is a combinational circuit that performs subtraction of three bits: minuend (A), subtrahend (B), and borrow-in (Bᵢₙ). It produces a difference (D) and a borrow-out (Bₒᵤₜ).

**Inputs:**
- A: Minuend bit
- B: Subtrahend bit
- Bᵢₙ: Borrow from previous stage

**Outputs:**
- D: Difference
- Bₒᵤₜ: Borrow to next stage

**Operation:** D = A - B - Bᵢₙ

---

### **TRUTH TABLE**

```
 A | B | Bᵢₙ | D (Difference) | Bₒᵤₜ (Borrow)
---|---|-----|----------------|---------------
 0 | 0 | 0   |       0        |      0
 0 | 0 | 1   |       1        |      1
 0 | 1 | 0   |       1        |      1
 0 | 1 | 1   |       0        |      1
 1 | 0 | 0   |       1        |      0
 1 | 0 | 1   |       0        |      0
 1 | 1 | 0   |       0        |      0
 1 | 1 | 1   |       1        |      1
```

**Explanation:**
- Row 0: 0 - 0 - 0 = 0, no borrow
- Row 1: 0 - 0 - 1 = 1 (with borrow 1), borrow needed
- Row 2: 0 - 1 - 0 = 1 (with borrow 1), borrow needed
- Row 3: 0 - 1 - 1 = 0 (with borrow 1), borrow needed
- Row 4: 1 - 0 - 0 = 1, no borrow
- Row 5: 1 - 0 - 1 = 0, no borrow
- Row 6: 1 - 1 - 0 = 0, no borrow
- Row 7: 1 - 1 - 1 = 1 (with borrow 1), borrow needed

---

### **BOOLEAN EXPRESSIONS**

**K-Map for Difference (D):**
```
      BBᵢₙ
A     00  01  11  10
    ┌───┬───┬───┬───┐
0   │ 0 │ 1 │ 0 │ 1 │
    ├───┼───┼───┼───┤
1   │ 1 │ 0 │ 1 │ 0 │
    └───┴───┴───┴───┘
```

**D = A ⊕ B ⊕ Bᵢₙ** (Three-way XOR)

**K-Map for Borrow (Bₒᵤₜ):**
```
      BBᵢₙ
A     00  01  11  10
    ┌───┬───┬───┬───┐
0   │ 0 │ 1 │ 1 │ 1 │
    ├───┼───┼───┼───┤
1   │ 0 │ 0 │ 1 │ 0 │
    └───┴───┴───┴───┘
```

**Bₒᵤₜ = A'B + A'Bᵢₙ + BBᵢₙ**
or
**Bₒᵤₜ = A'B + Bᵢₙ(A ⊕ B)'**
or
**Bₒᵤₜ = A'(B + Bᵢₙ) + BBᵢₙ**

---

### **LOGIC DIAGRAM**

**Method 1: Using Basic Gates**

```
      A ──┬────────────── XOR ──┬──── XOR ──── D (Difference)
          │                      │
      B ──┼────────┬──── XOR ───┘
          │        │
          │        └──── NOT ────┐
          │                      │
      Bᵢₙ─┼──────────────────────┼─── AND ──┐
          │                      │          │
          │        ┌─── NOT      │          │
          │        │             │          ├─── OR ─── Bₒᵤₜ
          └────────┼──── AND ────┘          │
                   │                        │
      B ───────────┴──── AND ───────────────┤
                                            │
      Bᵢₙ──────────────── AND ──────────────┘
                   │
      B ───────────┘
```

**Method 2: Using Half Subtractors**

A full subtractor can be implemented using two half subtractors.

**Half Subtractor:**
- Inputs: A, B
- Outputs: D = A ⊕ B, B₀ᵤₜ = A'B

**Full Subtractor using Half Subtractors:**

```
      A ──────┐
              ├─ Half Sub 1 ── D₁ ──┐
      B ──────┘           B₁         │
                           │         ├─ Half Sub 2 ── D (Final)
      Bᵢₙ─────────────────┼─────────┘           B₂
                           │                      │
                           │                      │
                           └──────── OR ──────────┘── Bₒᵤₜ
```

**Circuit Description:**
1. First half subtractor: Subtracts B from A
   - D₁ = A ⊕ B
   - B₁ = A'B

2. Second half subtractor: Subtracts Bᵢₙ from D₁
   - D = D₁ ⊕ Bᵢₙ = A ⊕ B ⊕ Bᵢₙ
   - B₂ = D₁'Bᵢₙ

3. OR gate combines borrows:
   - Bₒᵤₜ = B₁ + B₂

---

### **DETAILED GATE-LEVEL IMPLEMENTATION**

```
           ┌─────┐
      A ───┤     │
           │ XOR │─── X (intermediate)
      B ───┤     │
           └─────┘

           ┌─────┐
      X ───┤     │
           │ XOR │─── D (Difference)
     Bᵢₙ───┤     │
           └─────┘

           ┌─────┐
      A ───┤ NOT │─── A'
           └─────┘

           ┌─────┐
      A' ──┤     │
           │ AND │─── Term1
      B ───┤     │
           └─────┘

           ┌─────┐
      A' ──┤     │
           │ AND │─── Term2
     Bᵢₙ───┤     │
           └─────┘

           ┌─────┐
      B ───┤     │
           │ AND │─── Term3
     Bᵢₙ───┤     │
           └─────┘

           ┌─────┐
   Term1 ──┤     │
   Term2 ──┤ OR  │─── Bₒᵤₜ (Borrow)
   Term3 ──┤     │
           └─────┘
```

---

### **APPLICATIONS**

1. **Binary Subtraction:** Multi-bit binary subtractors
2. **Arithmetic Logic Units (ALU):** Performing subtraction operations
3. **Comparators:** Magnitude comparison circuits
4. **BCD Subtractors:** Decimal arithmetic
5. **Digital Calculators:** Arithmetic operations

**4-bit Subtractor using Full Subtractors:**
```
A₃B₃   A₂B₂   A₁B₁   A₀B₀
 │ │    │ │    │ │    │ │
 ↓ ↓    ↓ ↓    ↓ ↓    ↓ ↓
┌────┐ ┌────┐ ┌────┐ ┌────┐
│ FS │←│ FS │←│ FS │←│ FS │← 0
└────┘ └────┘ └────┘ └────┘
  │      │      │      │
  D₃     D₂     D₁     D₀
```

---

## Summary

This document covers comprehensive previous year questions with detailed answers for:
- **Module 1:** Number systems, codes, Boolean algebra, simplification techniques
- **Module 2:** Combinational circuits (MUX, DEMUX, decoders, adders, subtractors, comparators)

All answers include truth tables, K-maps, logic diagrams, and practical applications relevant to VTU CSE 3rd semester DDCO (2022 Scheme).

---

**Note:** Practice these questions thoroughly. Focus on:
1. Number system conversions
2. Boolean algebra simplification
3. K-map techniques
4. Circuit design and implementation
5. Understanding truth tables and logic diagrams

Good luck with your exams!
