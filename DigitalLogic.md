# DIGITAL LOGIC — Complete GATE Notes

---

## PART 1: Big Picture

**What is this topic?**

Digital Logic is the study of how computers "think" using only two values — `0` and `1` (called **bits**, short for binary digits). Every circuit inside a computer — the processor, memory, calculator, even a traffic light controller — is built from tiny switches (transistors) that are either ON (1) or OFF (0). Digital Logic teaches you how to combine millions of these simple ON/OFF switches into circuits that can add numbers, remember data, count events, and make decisions.

**Why does it exist?**

Real-world signals (sound, temperature, voltage) are continuous (**analog**) and easily corrupted by noise. Digital signals only have two levels, so even if there is some noise, the circuit can still tell whether it meant "0" or "1." This makes digital systems reliable, easy to design, and easy to scale — you can build a calculator or a supercomputer using the same basic building blocks.

**What problem does it solve?**

It solves the problem of **building reliable, predictable machines out of simple components**. Instead of designing one giant complicated circuit for every task, engineers design small, well-understood building blocks (gates, flip-flops, counters) and combine them like Lego blocks to build anything — a calculator, a CPU, a memory chip, or a washing machine controller.

**Where is it used in Computer Science?**

- Design of **processors (CPUs)** — the ALU (Arithmetic Logic Unit) that adds/subtracts numbers is built from logic gates.
- **Computer memory** (RAM, registers) — built from flip-flops and latches.
- **Computer architecture** — instruction decoding, control units.
- **Embedded systems** — counters, timers, controllers.
- **Communication systems** — multiplexers/demultiplexers for signal routing.

**Why does GATE ask questions from it?**

Digital Logic is the **foundation layer** of Computer Organization and Architecture. GATE tests it because:
- It has clean, well-defined rules — perfect for numerical and conceptual questions.
- It connects directly to CPU design, which is a major GATE syllabus area.
- It has many "trap" areas (number representation, minimization, timing) where a small mistake changes the entire answer — ideal for testing precision.

---

## PART 2: Teach Every Subtopic

The subtopics you gave me naturally fall into **four groups**. I will teach them in this order (this order also builds intuition better than the book's order, since Number Systems is the language everything else is written in):

1. **Number Systems** (the language of digital logic)
2. **Logic Functions & Minimization** (the grammar — how to build and simplify logical statements)
3. **Combinational Circuits** (circuits with no memory — output depends only on current input)
4. **Sequential Circuits** (circuits with memory — output depends on current input + past history)

---

# GROUP A: NUMBER SYSTEMS

## A.1 Decimal Number System

**Concept:**
The decimal system is the one you already use daily. It has **10 symbols**: 0–9. It is called **base-10** or **radix-10**.

**How it works:**
Each digit's value depends on its **position** (place value). For a number like present in the form:

$$N = d_n \times 10^n + d_{n-1} \times 10^{n-1} + \dots + d_0 \times 10^0$$

Example: `present in present in present in present in present in`

Let's just take **345**:
- 3 is in the hundreds place → 3 × 10² = 300
- 4 is in the tens place → 4 × 10¹ = 40
- 5 is in the units place → 5 × 10⁰ = 5
- Total = 345 ✅ (this is called **positional/weighted number system**)

**Key Takeaways:**
- Decimal = base 10, digits 0–9.
- Every digit's value = digit × (base)^(position).
- This "weighted position" idea is the master key to understanding ALL number systems (binary, octal, hex).

---

## A.2 Binary Number System

**Concept:**
Binary is base-2. It uses only **2 symbols: 0 and 1**. Computers use binary because a transistor (switch) naturally has 2 stable states: OFF (0) and ON (1).

**How it works:**
Same positional idea as decimal, but the base is 2:

$$N = b_n \times 2^n + b_{n-1} \times 2^{n-1} + \dots + b_0 \times 2^0$$

**Example:** Convert binary `1011` to decimal:
- 1×2³ + 0×2² + 1×2¹ + 1×2⁰
- = 8 + 0 + 2 + 1 = **11**

**Important terms:**
- **Bit** = single binary digit (0 or 1).
- **Nibble** = 4 bits.
- **Byte** = 8 bits.
- **LSB (Least Significant Bit)** = rightmost bit (smallest weight).
- **MSB (Most Significant Bit)** = leftmost bit (largest weight).

**Key Takeaways:**
- Binary = base 2, only 0 and 1.
- Used because hardware can reliably distinguish only 2 voltage levels.
- MSB has the highest weight, LSB has the lowest weight — mixing these up is a very common mistake.

---

## A.3 Numbers with Different Bases

**Concept:**
Besides decimal (base 10) and binary (base 2), GATE also uses:
- **Octal** — base 8, digits 0–7.
- **Hexadecimal (Hex)** — base 16, digits 0–9 and A–F (A=10, B=11, C=12, D=13, E=14, F=15).

**Why these specific bases?**
Because 8 = 2³ and 16 = 2⁴. This means **1 octal digit = exactly 3 binary bits**, and **1 hex digit = exactly 4 binary bits**. This makes octal/hex a "shorthand" for long binary strings — much easier for humans to read and write.

**Example:** Hex `2F` = binary `0010 1111` (each hex digit → 4 bits directly, no big conversion needed).

**Key Takeaways:**
- Common bases in GATE: 2 (binary), 8 (octal), 10 (decimal), 16 (hex).
- Octal digit ↔ 3 bits; Hex digit ↔ 4 bits (memorize this — it saves huge time).
- Any base r system uses digits from 0 to (r−1).

---

## A.4 Conversion of Number Systems

**Concept:**
This is about converting a number from one base to another. There are two main directions:

**1. Any base → Decimal:** Use the weighted-sum formula (multiply each digit by base^position and add).

**2. Decimal → Any base:** Use **repeated division** method.
- Divide the decimal number by the target base repeatedly.
- Note the remainder each time.
- Read remainders **bottom to top** (last remainder is MSB).

**Example:** Convert decimal 25 to binary:
- 25 ÷ 2 = 12, remainder **1**
- 12 ÷ 2 = 6, remainder **0**
- 6 ÷ 2 = 3, remainder **0**
- 3 ÷ 2 = 1, remainder **1**
- 1 ÷ 2 = 0, remainder **1**
- Reading bottom to top: **11001**

**3. Base A → Base B (both non-decimal):** Easiest method — convert Base A → Decimal → Base B. 

**Shortcut for binary ↔ octal ↔ hex:** Since 8 = 2³ and 16 = 2⁴, group binary bits in sets of 3 (for octal) or 4 (for hex) starting from the LSB, and convert each group directly — no need to go through decimal.

**Example:** Binary `101110` → Octal: group in 3s from right → `101 110` → `5 6` → Octal **56**.

**Key Takeaways:**
- Any base → Decimal: multiply-and-add using place values.
- Decimal → Any base: repeated division, read remainders bottom-to-top.
- Binary ↔ Octal/Hex: use direct grouping (3 bits/4 bits), don't waste time going through decimal.
- Common mistake: reading remainders top-to-bottom instead of bottom-to-top.

---

## A.5 Conversion of Real Number (Numbers with Fractional Part)

**Concept:**
A real number has two parts: an **integer part** (before the point) and a **fractional part** (after the point). Each part is converted using a **different method**.

**How it works:**
- **Integer part** → convert using repeated **division** (as shown above).
- **Fractional part** → convert using repeated **multiplication** by the target base; take the **integer part** generated each time as the digit, and read them **top to bottom**.

**Example:** Convert decimal 0.625 to binary:
- 0.625 × 2 = 1.25 → integer part **1**
- 0.25 × 2 = 0.50 → integer part **0**
- 0.50 × 2 = 1.00 → integer part **1**
- Stop (fractional part became 0)
- Reading top to bottom: **0.101**

**Key Takeaways:**
- Integer part: divide repeatedly, read remainders bottom-up.
- Fractional part: multiply repeatedly, read integer-carries top-down.
- Direction of reading is opposite for the two parts — a very common source of silly mistakes.

---

## A.6 Comparison of Number Systems

| Feature | Binary | Octal | Decimal | Hexadecimal |
|---|---|---|---|---|
| Base (radix) | 2 | 8 | 10 | 16 |
| Digits used | 0, 1 | 0–7 | 0–9 | 0–9, A–F |
| Bits per digit | 1 | 3 | ~3.32 | 4 |
| Used for | Hardware-level representation | Compact binary shorthand (older systems) | Human-friendly | Memory addresses, compact binary shorthand (modern systems) |

**Key Takeaways:**
- Hardware always works in binary; octal/hex exist purely for human convenience.
- Hex is more popular today because 4-bit grouping aligns with bytes (8 bits = 2 hex digits).

---

## A.7 Signed Binary Integers

**Concept:**
Binary numbers we've seen so far are **unsigned** (only positive). But computers must represent negative numbers too. There are 3 common representations:

| Representation | How it works | Range (n bits) | Zero representation |
|---|---|---|---|
| **Sign-Magnitude** | MSB = sign (0=+, 1=−), remaining bits = magnitude | −(2^(n-1)−1) to +(2^(n-1)−1) | Two zeros: +0 and −0 |
| **1's Complement** | Negative number = flip all bits of positive number | −(2^(n-1)−1) to +(2^(n-1)−1) | Two zeros: +0 and −0 |
| **2's Complement** | Negative number = 1's complement + 1 | −(2^(n-1)) to +(2^(n-1)−1) | Only one zero |

**Example (4-bit representation of −5):**
- +5 = `0101`
- Sign-Magnitude: flip sign bit → `1101`
- 1's Complement: flip all bits of 0101 → `1010`
- 2's Complement: 1's complement + 1 → `1010 + 1 = 1011`

**Key Takeaways:**
- **2's complement is what all modern computers actually use** — because it has a single zero and addition/subtraction work directly without special-casing the sign.
- Range asymmetry: 2's complement can represent one extra negative number (e.g., 4-bit range is −8 to +7, not −7 to +7).
- Common mistake: forgetting that 1's complement and sign-magnitude have TWO representations of zero, which wastes one bit pattern.

---

## A.8 Binary Fractions

**Concept:**
Just like decimal has fractions (0.5, 0.75), binary also has fractional numbers, written after a **binary point**. Each position after the point has a **negative power of 2** as weight.

**How it works:**
$$0.b_1 b_2 b_3 \dots = b_1 \times 2^{-1} + b_2 \times 2^{-2} + b_3 \times 2^{-3} + \dots$$

**Example:** Binary `0.101` = 1×2⁻¹ + 0×2⁻² + 1×2⁻³ = 0.5 + 0 + 0.125 = **0.625**

**Key Takeaways:**
- First position after binary point = 2⁻¹ = 0.5, second = 2⁻² = 0.25, third = 2⁻³ = 0.125, and so on.
- Not all decimal fractions convert to a *finite* binary fraction (e.g., 0.1 in decimal is an infinitely repeating binary fraction) — this is a classic GATE trap and the root cause of floating-point rounding errors in real computers.

---

## A.9 Conversion of Decimal Fraction to Binary Fraction

**Concept:**
This is the specific technique (already introduced in A.5) for converting only the fractional part of a decimal number into binary.

**Step-by-step method:**
1. Multiply the fractional part by 2.
2. Record the integer part (0 or 1) that appears — this is the next binary digit.
3. Take the **remaining fractional part** and repeat.
4. Stop when the fraction becomes exactly 0, or when you've generated enough bits for the required precision.
5. Read the recorded digits **top to bottom** (in the order generated).

**Example:** Convert 0.3 (decimal) to binary (4 bits):
- 0.3 × 2 = 0.6 → digit **0**
- 0.6 × 2 = 1.2 → digit **1** (carry forward 0.2)
- 0.2 × 2 = 0.4 → digit **0**
- 0.4 × 2 = 0.8 → digit **0**
- Result ≈ **0.0100...** (this never terminates exactly — a repeating binary fraction)

**Key Takeaways:**
- Multiply-and-track-integer-part method; read top to bottom.
- Many decimal fractions (like 0.1, 0.3) never terminate in binary — this causes real floating-point precision errors in computers.
- If the question gives a limited number of bits, you must **truncate or round**, and GATE sometimes tests both.

---

## A.10 Binary Addition and Subtraction

**Concept:**
Binary arithmetic follows the same logic as decimal arithmetic (carry/borrow), but with only two digits.

**Binary Addition Rules:**
| A | B | Sum | Carry |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 |

**Example:** `1011 + 0110`
```
  1011
+ 0110
------
 10001
```

**Binary Subtraction (direct method) Rules:**
| A | B | Difference | Borrow |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 1 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 0 |

**Important — how computers actually subtract:**
Real hardware does NOT do direct borrow-based subtraction. Instead: **A − B = A + (2's complement of B)**. This lets the same adder circuit be reused for both addition and subtraction — a very important GATE concept (used in ALU design).

**Key Takeaways:**
- Direct subtraction uses borrow logic (like decimal), but hardware avoids this.
- Hardware subtraction trick: **A − B = A + 2's complement of B**, then discard any final carry-out (if the numbers fit within the given bit width).
- If a carry-out of 1 is generated in 2's complement addition/subtraction of same-sign or expected-range numbers, it's usually just discarded — but watch for **overflow** (see Complements section) which is a very common GATE trap.

---

## A.11 Complements

**Concept:**
"Complement" means a transformed version of a number used mainly to represent negative numbers and simplify subtraction into addition. There are two types per base: **(r−1)'s complement** and **r's complement**, where r is the base.

**For binary (r = 2):**

| Type | Rule | Example (for `0110`) |
|---|---|---|
| **1's Complement** ((r−1)'s complement) | Flip every bit (0→1, 1→0) | `1001` |
| **2's Complement** (r's complement) | 1's complement + 1 | `1010` |

**Shortcut for 2's complement (without computing 1's complement first):**
Starting from the LSB, copy all bits unchanged **up to and including the first 1**, then flip all remaining bits to the left.

Example: `0110` → LSB side is `0`, copy it → then copy the next `1` unchanged → then flip remaining `01` → `10` → Result: `1010` ✅ (matches above)

**Why complements matter — subtraction as addition:**
To compute A − B in n-bit binary:
1. Take 2's complement of B.
2. Add it to A.
3. If there's a carry out of the MSB, discard it (result is correct, positive).
4. If there's no carry out, the result is negative and is itself in 2's complement form (you may need to re-complement to read its magnitude).

**Overflow Rule (very important for GATE):**
Overflow occurs in 2's complement addition when:
- Two **positive** numbers are added and the result appears **negative**, OR
- Two **negative** numbers are added and the result appears **positive**.
- (Adding numbers of *different* signs can NEVER cause overflow.)

Formally: **Overflow = Carry into MSB XOR Carry out of MSB**

**Key Takeaways:**
- 1's complement = flip all bits; 2's complement = flip all bits + 1.
- Fast 2's complement trick: keep bits up to first 1 (from LSB) unchanged, flip the rest.
- Subtraction via addition: A − B = A + 2's complement(B); discard final carry.
- Overflow only happens when adding two numbers of the **same sign**; detect it via Carry-in XOR Carry-out of the sign bit.

---

## A.12 Floating-Point Representation

**Concept:**
Integers can't represent very large numbers or fractions efficiently with a fixed number of bits. Floating point solves this the same way scientific notation does in decimal: represent a number as **(sign) × (mantissa) × (base)^(exponent)**, so a wide range of magnitudes can be covered with limited bits.

### A.12.1 Decimal Cases (Scientific Notation Recap)

A decimal number like 45900 can be written as **4.59 × 10⁴**. This is called **normalized form** — exactly one non-zero digit before the decimal point.

### A.12.2 Binary Cases (IEEE 754 Standard)

**Concept:**
Computers store floating point numbers using the **IEEE 754** standard, dividing the bits into 3 fields:

$$\text{Value} = (-1)^{S} \times 1.M \times 2^{(E - \text{bias})}$$

| Field | Meaning |
|---|---|
| **S (Sign bit)** | 0 = positive, 1 = negative |
| **E (Exponent)** | Stored in **biased** form (see below) |
| **M (Mantissa/Fraction)** | Fractional part after normalizing to `1.xxxx × 2^k` form (the leading 1 is implicit/hidden and NOT stored) |

**Common formats:**

| Format | Total bits | Sign | Exponent | Mantissa | Bias |
|---|---|---|---|---|---|
| Single Precision | 32 | 1 | 8 | 23 | 127 |
| Double Precision | 64 | 1 | 11 | 52 | 1023 |

**Example:** Represent decimal 10.25 in single precision:
1. Convert to binary: 10.25 = `1010.01`
2. Normalize: `1.01001 × 2³`
3. Sign S = 0 (positive)
4. Exponent stored = actual exponent + bias = 3 + 127 = 130 = `10000010`
5. Mantissa = `01001` followed by zeros to fill 23 bits.

### A.12.3 Biased Notations for Exponent

**Concept:**
The exponent needs to represent both positive and negative values (very large and very small numbers), but IEEE 754 stores it as an **unsigned number with a bias added**, instead of using signed representation. This avoids needing a separate sign bit for the exponent and makes comparison of floating-point numbers easier (you can compare them like unsigned integers).

**Formula:**
$$\text{Stored Exponent} = \text{Actual Exponent} + \text{Bias}$$

Bias = 2^(k−1) − 1, where k = number of exponent bits.
- Single precision: k = 8 → Bias = 2⁷ − 1 = **127**
- Double precision: k = 11 → Bias = 2¹⁰ − 1 = **1023**

**Special reserved values (single precision):**

| Stored Exponent | Mantissa | Meaning |
|---|---|---|
| 00000000 (all 0s) | 0 | Zero |
| 00000000 (all 0s) | ≠0 | Denormalized (very small) number |
| 11111111 (all 1s) | 0 | Infinity |
| 11111111 (all 1s) | ≠0 | NaN (Not a Number) |
| Anything else | any | Normalized number |

**Key Takeaways:**
- IEEE 754 = Sign + Biased Exponent + Mantissa (leading 1 implicit).
- Bias = 2^(k−1) − 1; memorize 127 (single) and 1023 (double).
- All-0 and all-1 exponents are **reserved** — not ordinary numbers.
- Common GATE trap: forgetting the implicit leading 1 in the mantissa, or messing up bias arithmetic.

---

# GROUP B: LOGIC FUNCTIONS & MINIMIZATION

## B.1 Basic Logical Functions

**Concept:**
Digital circuits make decisions using **Boolean logic** — a system of TRUE/FALSE (1/0) reasoning invented by George Boole. The three most fundamental logical operations are:

| Operation | Symbol | Meaning |
|---|---|---|
| **AND** | `.` or `∧` | Output is 1 only if ALL inputs are 1 |
| **OR** | `+` or `∨` | Output is 1 if ANY input is 1 |
| **NOT** | `'` or `¬` or overline | Inverts the input (0→1, 1→0) |

**Truth tables:**

AND: `A.B`
| A | B | Output |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

OR: `A+B`
| A | B | Output |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 1 |

NOT: `A'`
| A | Output |
|---|---|
| 0 | 1 |
| 1 | 0 |

**Key Takeaways:**
- AND = "all must agree," OR = "any one is enough," NOT = "flip it."
- These 3 operations are enough to build ANY logical function (this is called **functional completeness**).
- Think of AND like multiplication and OR like addition of 0s and 1s — helps remember the truth tables quickly.

---

## B.2 Logic Gates

**Concept:**
A **logic gate** is the physical hardware circuit that implements a logical function (AND, OR, NOT, etc.) using transistors. It's the smallest physical building block of digital circuits.

**All the gates:**

| Gate | Symbol Expression | Description | Truth Table Behavior |
|---|---|---|---|
| **AND** | A.B | Output 1 only if all inputs 1 | Basic AND |
| **OR** | A+B | Output 1 if any input 1 | Basic OR |
| **NOT** | A' | Inverter | Flips input |
| **NAND** | (A.B)' | AND followed by NOT | Output 0 only if all inputs 1 |
| **NOR** | (A+B)' | OR followed by NOT | Output 1 only if all inputs 0 |
| **XOR** | A⊕B | Output 1 if inputs are DIFFERENT | "Odd number of 1s" |
| **XNOR** | (A⊕B)' | Output 1 if inputs are SAME | "Even number of 1s" |

**XOR/XNOR truth tables (most commonly confused):**

| A | B | XOR (A⊕B) | XNOR |
|---|---|---|---|
| 0 | 0 | 0 | 1 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 |

**Common mistakes:**
- Confusing NAND/NOR outputs — remember NAND is "1 unless all inputs are 1"; NOR is "0 unless all inputs are 0."
- Forgetting that XOR of many inputs = 1 when an **odd** number of inputs are 1 (very useful in parity-check questions).

**Key Takeaways:**
- 7 basic gates: AND, OR, NOT, NAND, NOR, XOR, XNOR.
- XOR checks "difference," XNOR checks "sameness" — good way to remember.
- NAND and NOR are called "universal" (explained next) because entire circuits can be built using only them.

---

## B.3 Universal Gates

**Concept:**
A gate is called **universal** if you can build AND, OR, and NOT — and therefore ANY logic circuit — using only that one type of gate. **NAND** and **NOR** are the two universal gates.

**Why does this matter?**
In real chip manufacturing, using only ONE type of gate everywhere simplifies fabrication and reduces cost. This is why NAND/NOR gates are so heavily emphasized.

**How to build basic gates using only NAND:**

| Target Gate | NAND-only construction |
|---|---|
| NOT (A') | Tie both inputs of a NAND gate to A → NAND(A,A) = (A.A)' = A' |
| AND (A.B) | NAND(A,B) then invert using a NAND-based NOT |
| OR (A+B) | Invert A and B individually (NAND-NOT), then NAND them together (De Morgan's law) |

**Key Takeaways:**
- NAND and NOR are universal — can implement AND, OR, NOT (and hence any Boolean function) alone.
- XOR and XNOR are **NOT** universal by themselves.
- GATE loves asking "minimum number of NAND/NOR gates needed to implement X" — practice converting expressions using De Morgan's Law.

---

## B.4 Boolean Expressions

**Concept:**
A Boolean expression is a mathematical formula built from Boolean variables (A, B, C…) combined using AND, OR, NOT, that represents the logical behavior of a circuit.

**Important Boolean Algebra Laws (rules used to simplify expressions):**

| Law | Rule |
|---|---|
| Identity | A+0=A, A.1=A |
| Null | A+1=1, A.0=0 |
| Idempotent | A+A=A, A.A=A |
| Complement | A+A'=1, A.A'=0 |
| Commutative | A+B=B+A, A.B=B.A |
| Associative | (A+B)+C=A+(B+C) |
| Distributive | A.(B+C)=A.B+A.C |
| Absorption | A+A.B=A, A.(A+B)=A |
| **De Morgan's** | (A+B)' = A'.B' , (A.B)' = A'+B' |

**Key Takeaways:**
- De Morgan's Law is the MOST used law in GATE — it lets you convert between AND/OR forms and is essential for NAND/NOR gate conversions.
- Absorption law is often missed and can drastically shorten simplification.
- Always double check complement law (A.A' = 0, not A).

---

## B.5 Forms of Boolean Expressions

**Concept:**
Any Boolean function can be written in a few "standard" forms, which makes it easy to compare, simplify, and implement in circuits.

| Form | Description | Example (for F = A'B + AB') |
|---|---|---|
| **SOP (Sum of Products)** | OR of AND terms | A'B + AB' |
| **POS (Product of Sums)** | AND of OR terms | (A+B).(A'+B') |
| **Canonical SOP (Minterm form)** | SOP where every term contains ALL variables (each term = a **minterm**, denoted Σm) | Σm(1,2) |
| **Canonical POS (Maxterm form)** | POS where every term contains ALL variables (each term = a **maxterm**, denoted ΠM) | ΠM(0,3) |

**Minterm/Maxterm relationship:**
- A **minterm** is a product (AND) term where every variable appears exactly once (true or complemented) — it equals 1 for exactly ONE row of the truth table.
- A **maxterm** is a sum (OR) term where every variable appears exactly once — it equals 0 for exactly ONE row of the truth table.
- **Minterm index = Maxterm index that is NOT included.** i.e., ΠM(list) = Σm(all indices NOT in list).

**Example:** For 2 variables A, B — minterms: m0=A'B', m1=A'B, m2=AB', m3=AB.

**Key Takeaways:**
- SOP/Canonical SOP → built from minterms (rows where output = 1).
- POS/Canonical POS → built from maxterms (rows where output = 0).
- Minterm list and Maxterm list of the same function are **complementary sets** covering all row indices — a favorite GATE conversion trick.

---

## B.6 Minimization of Boolean Expression

**Concept:**
A Boolean expression derived directly from a truth table is often long and redundant. Minimization means simplifying it to use the **fewest literals and terms** possible — this means fewer gates, less cost, less delay in real hardware.

**Methods:**
1. **Algebraic Method** — apply Boolean laws (from B.4) manually. Good for simple expressions but error-prone for larger ones.
2. **Karnaugh Map (K-Map)** — visual grid method (explained in B.8/B.9), much faster and more reliable, standard GATE tool.
3. **Quine-McCluskey Method** — tabular method, useful when there are too many variables for a K-Map (5+), and can be automated/programmed.

**Key Takeaways:**
- Goal: fewest literals (variable occurrences) and fewest terms.
- K-Map is preferred for up to 4-5 variables; beyond that, Quine-McCluskey is more systematic.
- A minimized SOP expression corresponds to fewer/smaller AND-OR gates — directly linked to circuit cost.

---

## B.7 Truth Table

**Concept:**
A truth table lists the output of a Boolean function for **every possible combination** of inputs. It is the "ground truth" definition of any logic function.

**How to build one:**
1. For n input variables, there are 2ⁿ rows (all combinations).
2. List all combinations in binary order (usually 0 to 2ⁿ−1).
3. Compute the output for each row using the function's logic.

**Example:** For F = A XOR B:
| A | B | F |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

**Key Takeaways:**
- 2ⁿ rows for n variables — always double-check you haven't missed a row.
- Truth table rows where output=1 → minterms; rows where output=0 → maxterms.
- It is the universal starting point for deriving SOP, POS, or K-Maps.

---

## B.8 Karnaugh's Map (K-Map)

**Concept:**
A K-Map is a grid-based visual tool to simplify Boolean expressions without doing tedious algebra. It arranges truth table outputs in a special grid where **adjacent cells differ by only 1 bit** (this ordering is called **Gray Code**), so that adjacent 1s can be grouped and simplified.

**How it works — step by step:**
1. Draw a grid: rows and columns labeled with variable combinations in **Gray code order** (00, 01, 11, 10 — NOT 00,01,10,11).
2. Place a 1 in every cell corresponding to a minterm where the function is 1 (place 0 for maxterms, or X for don't-cares).
3. Group adjacent 1s into rectangles of size 1, 2, 4, 8, 16… (powers of 2 only).
4. Groups can wrap around edges (K-Map is like a torus/cylinder — top-bottom and left-right edges are adjacent).
5. Make groups as LARGE as possible (bigger group = fewer literals in that term).
6. Each group becomes one product term — write only the variables that stay CONSTANT across the whole group (variables that change within the group are dropped).
7. OR all the group terms together for the final minimized SOP expression.

**Example:** F(A,B) = Σm(0,1,3) for 2 variables:
```
        B=0   B=1
A=0  |   1  |  1  |
A=1  |   0  |  1  |
```
- Group {m0,m1} (top row) → A=0 constant, B changes → term = A'
- Group {m1,m3} (right column) → B=1 constant, A changes → term = B
- Minimized: F = A' + B

**Key Takeaways:**
- Gray code ordering (only 1 bit changes between adjacent cells) is the entire trick behind why K-Maps work.
- Groups must be powers of 2 (1, 2, 4, 8...) in size, and as large as possible.
- Variables that change across a group are eliminated; only unchanging variables remain in that term.
- K-Map edges wrap around — a very commonly missed grouping opportunity in GATE.

---

## B.9 Drawing Karnaugh's Map

**Concept:**
This is the practical procedure for constructing a K-Map correctly for different numbers of variables.

**Step-by-step for a 4-variable K-Map (most common in GATE, variables A,B,C,D):**
1. Draw a 4×4 grid (16 cells for 16 minterms, since 2⁴=16).
2. Label rows with AB in Gray code order: 00, 01, 11, 10.
3. Label columns with CD in Gray code order: 00, 01, 11, 10.
4. Each cell corresponds to a minterm number = binary value of (row label)(column label) combined.
5. Fill in 1s (from given minterms), 0s (from maxterms/implied), and X (don't cares, if given).
6. Group and simplify as per B.8.

**Cell-to-minterm mapping example (4-variable):**

| AB \ CD | 00 | 01 | 11 | 10 |
|---|---|---|---|---|
| **00** | m0 | m1 | m3 | m2 |
| **01** | m4 | m5 | m7 | m6 |
| **11** | m12 | m13 | m15 | m14 |
| **10** | m8 | m9 | m11 | m10 |

**Don't Care conditions (X):**
- Used when certain input combinations never occur in practice (so their output doesn't matter).
- Can be treated as EITHER 0 or 1 — whichever gives a bigger/better grouping — to help minimize further.
- Don't cares are NOT required to be included in a group; include only if it helps make a larger group.

**Key Takeaways:**
- Always use Gray code labeling (00,01,11,10) — NOT natural binary order (00,01,10,11).
- Memorize the minterm position grid above; misplacing minterms is the #1 cause of wrong answers.
- Use don't-cares strategically to enlarge groups; you're never forced to circle them.
- K-Map wraps: leftmost and rightmost columns are adjacent, topmost and bottommost rows are adjacent, AND all 4 corners are adjacent to each other.

---

# GROUP C: COMBINATIONAL CIRCUITS

**Prerequisite concept:** A **combinational circuit** is a circuit whose output depends ONLY on the current input values — it has NO memory of past inputs. Contrast this with sequential circuits (Group D), which DO remember past states. Combinational circuits are built purely from gates (AND, OR, NOT, etc. from Group B).

## C.1 Arithmetic Circuit

**Concept:**
These are combinational circuits designed to perform arithmetic operations — mainly addition and subtraction — using logic gates.

**Half Adder** (adds 2 single bits, no carry-in):
| A | B | Sum | Carry |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 |

Formulas: **Sum = A ⊕ B**, **Carry = A.B**

**Full Adder** (adds 2 bits PLUS a carry-in, needed for multi-bit addition):
Inputs: A, B, Cin. Outputs: Sum, Cout.

Formulas: **Sum = A ⊕ B ⊕ Cin**, **Cout = AB + BCin + ACin** (majority function — Cout=1 if at least 2 of the 3 inputs are 1)

**Built from half adders:** A Full Adder = 2 Half Adders + 1 OR gate.

**Ripple Carry Adder:** Chain of Full Adders where Cout of one stage feeds Cin of the next — used to add multi-bit numbers. Downside: **delay accumulates** because each stage must wait for the previous carry (this "ripple" delay is a classic GATE numerical topic — total delay ∝ number of bits).

**Key Takeaways:**
- Half Adder: 2 inputs, no carry-in; Full Adder: 3 inputs (includes carry-in).
- Sum uses XOR logic; Carry uses AND/majority logic.
- Ripple Carry Adder delay = n × (delay of one full adder) for n bits — a common numerical GATE question.
- Common mistake: confusing half adder and full adder formulas, especially forgetting Cin in full adder's Sum equation.

---

## C.2 Decoders

**Concept:**
A decoder converts a binary code (n input lines) into one active output line out of 2ⁿ possible outputs — it "decodes" which specific combination was given. Think of it as "activate exactly one output based on the input pattern."

**How it works:**
- An n-to-2ⁿ decoder has n inputs and 2ⁿ outputs.
- For each input combination, exactly ONE output line becomes 1 (active), rest are 0 (this is "one-hot" output).
- Each output line is essentially a single **minterm** — this is why decoders are extremely useful for implementing Boolean functions directly (a decoder + OR gates = any SOP function).

**Example:** A 2-to-4 decoder — inputs A,B; outputs D0,D1,D2,D3:
| A | B | D0 | D1 | D2 | D3 |
|---|---|---|---|---|---|
| 0 | 0 | 1 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 | 0 | 0 |
| 1 | 0 | 0 | 0 | 1 | 0 |
| 1 | 1 | 0 | 0 | 0 | 1 |

Each output Di corresponds to minterm mi.

**Using decoders to implement functions:** Since each decoder output = one minterm, you can implement ANY Boolean function by connecting an OR gate to the outputs corresponding to the minterms where the function = 1.

**Key Takeaways:**
- n-to-2ⁿ decoder: n inputs, 2ⁿ outputs, exactly one output active at a time.
- Each output = one minterm — this is the key link to Boolean expressions (Group B).
- Decoder + OR gates can implement ANY SOP Boolean function — a favorite GATE circuit-design question.
- Often includes an "Enable" input — when disabled, all outputs stay inactive regardless of input.

---

## C.3 Multiplexer (MUX)

**Concept:**
A multiplexer is a **"data selector"** — it selects ONE of many input lines and routes it to a single output line, based on select (control) lines. Think of it as a rotary switch choosing which input gets connected to output.

**How it works:**
- A 2ⁿ-to-1 MUX has 2ⁿ data inputs, n select lines, and 1 output.
- The binary value on the select lines determines WHICH input line is passed to the output.

**Example: 4-to-1 MUX** (inputs I0,I1,I2,I3; select lines S1,S0; output Y):
| S1 | S0 | Y |
|---|---|---|
| 0 | 0 | I0 |
| 0 | 1 | I1 |
| 1 | 0 | I2 |
| 1 | 1 | I3 |

**Formula (Boolean expression of a 4-to-1 MUX):**
$$Y = S1'S0'I0 + S1'S0 I1 + S1 S0' I2 + S1 S0 I3$$

**MUX as a universal function implementer (very important GATE trick):**
A 2ⁿ-to-1 MUX can implement any Boolean function of (n+1) variables by:
1. Putting n variables on the select lines.
2. Connecting each data input to 0, 1, the remaining variable, or its complement (determined by examining the truth table for each select combination).

**Key Takeaways:**
- MUX = many inputs → one output, chosen by select lines. ("Many to one, selector decides.")
- A 2ⁿ-to-1 MUX needs exactly n select lines.
- MUX-based function implementation is a VERY frequent GATE numerical question — practice mapping truth table rows to data-input values.
- Common mistake: mixing up MUX (many→one) with Decoder (one input pattern → many, one-hot output).

---

## C.4 Demultiplexer (DEMUX)

**Concept:**
A demultiplexer does the OPPOSITE of a MUX — it takes a SINGLE input and routes it to ONE of many output lines, chosen by select lines. Think of it as a single stream being "distributed" to one specific destination.

**How it works:**
- A 1-to-2ⁿ DEMUX has 1 data input, n select lines, 2ⁿ outputs.
- Based on the select line value, the single input value appears on exactly ONE output; all other outputs stay 0.

**Example: 1-to-4 DEMUX** (input D; select lines S1,S0; outputs Y0,Y1,Y2,Y3):
| S1 | S0 | Active Output |
|---|---|---|
| 0 | 0 | Y0 = D |
| 0 | 1 | Y1 = D |
| 1 | 0 | Y2 = D |
| 1 | 1 | Y3 = D |

**Relationship to Decoder:** A DEMUX is structurally very similar to a decoder with an Enable input — in fact, a decoder with enable IS a demultiplexer if you treat the enable line as the data input!

**Key Takeaways:**
- DEMUX = one input → many outputs, select line decides where it goes. (Opposite of MUX.)
- 1-to-2ⁿ DEMUX needs n select lines.
- Structurally identical to an enabled decoder — GATE often tests this equivalence.
- Common mistake: forgetting inactive outputs must be 0, not "don't care."

---

# GROUP D: SEQUENTIAL CIRCUITS

**Prerequisite concept:** Unlike combinational circuits, a **sequential circuit's** output depends on BOTH the current inputs AND the circuit's past history (its "**state**"). This memory is what lets computers count, store data, and run programs step by step. The memory element used is called a **flip-flop**.

## D.1 Flip-Flops

**Concept:**
A flip-flop is the basic 1-bit memory element of digital circuits — it can STORE a 0 or a 1 and holds that value until it's told to change. It changes state only at specific moments controlled by a **clock signal** (this is what makes it "sequential" and "synchronized").

**Types of Flip-Flops:**

| Type | Inputs | Behavior | Characteristic Equation |
|---|---|---|---|
| **SR (Set-Reset)** | S, R | S=1,R=0→Set(Q=1); S=0,R=1→Reset(Q=0); S=0,R=0→No change; S=1,R=1→**Invalid/Forbidden** | Q(next) = S + R'Q (with SR=0 restriction) |
| **JK** | J, K | Same as SR but J=1,K=1→**Toggle** (fixes SR's invalid state) | Q(next) = JQ' + K'Q |
| **D (Data/Delay)** | D | Output simply follows D at next clock edge | Q(next) = D |
| **T (Toggle)** | T | T=1→toggle output; T=0→hold output | Q(next) = T⊕Q |

**How it works step by step (generic):**
1. Flip-flop has a current state Q (0 or 1).
2. On every active clock edge (rising or falling, depending on design), it looks at its inputs.
3. Based on inputs and the characteristic equation, it computes the NEXT state.
4. The output updates to this next state ONLY at the clock edge (not continuously) — this is the key difference from a simple gate circuit.

**Key properties/rules:**
- SR flip-flop's S=1,R=1 combination is **forbidden** — output is unpredictable — a very common trap question.
- JK flip-flop fixes this by making J=K=1 mean "toggle" instead of invalid.
- D flip-flop is the simplest and most used in real registers — no invalid states.
- T flip-flop is mainly used in counters (toggling is exactly what counting needs).

**Key Takeaways:**
- 4 flip-flop types: SR, JK, D, T — know all 4 characteristic equations by heart.
- SR has a forbidden state (S=R=1); JK removes this problem via toggle behavior.
- D flip-flop = "Q next = D" — simplest possible memory behavior.
- T flip-flop = "Q next = T⊕Q" — toggles when T=1, used heavily in counters.

---

## D.2 I/O Interface (Flip-Flop Inputs/Outputs & Excitation Tables)

**Concept:**
This refers to how you determine WHAT inputs (S,R / J,K / D / T) are needed to make a flip-flop go from a given CURRENT state to a desired NEXT state. This reverse-lookup table is called an **Excitation Table** — it is essential for designing sequential circuits (counters, FSMs).

**Excitation Tables (memorize these — used constantly in circuit design):**

| Q(current) | Q(next) | S | R | J | K | D | T |
|---|---|---|---|---|---|---|---|
| 0 | 0 | 0 | X | 0 | X | 0 | 0 |
| 0 | 1 | 1 | 0 | 1 | X | 1 | 1 |
| 1 | 0 | 0 | 1 | X | 1 | 0 | 1 |
| 1 | 1 | X | 0 | X | 0 | 1 | 0 |

(X = don't care — either value works)

**How to use it:** When designing a counter/FSM, you know Q(current) and desired Q(next) for every state transition. Look up this table to find the exact input values needed to force that transition — then use K-Maps to derive the input equations (S, R, J, K, D, or T as a function of the current state).

**Key Takeaways:**
- Excitation table = reverse of the truth table (given current+next state, find required input).
- D flip-flop excitation is trivially D = Q(next) — no thinking required, which is why D is popular in design.
- JK's excitation table has the MOST don't-cares (X) — this gives simpler minimized equations, a reason JK is favored in exam-style hand design.

---

## D.3 State Diagram

**Concept:**
A state diagram is a visual graph representation of a sequential circuit's behavior: circles represent **states**, and arrows represent **transitions** between states (labeled with the input that causes the transition, and sometimes the output produced).

**How it's used:**
1. Identify all possible states the circuit can be in.
2. Draw one circle per state.
3. For every state and every possible input, draw an arrow to the next state, labeled `input/output`.
4. This diagram is then converted into a **state table**, and from there into flip-flop input equations using excitation tables + K-maps.

**Key Takeaways:**
- State diagram is the "blueprint" — always the starting point for designing any sequential system (FSM, counter).
- Number of flip-flops needed ≥ ceil(log₂(number of states)).
- Arrows must cover EVERY input possibility from EVERY state — missing a transition is a common design error.

---

## D.4 Applications of Flip-Flops

**Concept:**
Flip-flops aren't used standalone — they're combined to build higher-level useful circuits. Key applications:
- **Registers** — group of flip-flops storing a multi-bit value (e.g., an 8-bit register = 8 D flip-flops).
- **Counters** — flip-flops connected to count pulses (covered in D.5).
- **Shift Registers** — flip-flops connected to shift bits (covered in D.9).
- **Memory** — arrays of flip-flops/latches form the basis of RAM.
- **Finite State Machines (FSMs)** — general control logic for sequencing operations (e.g., traffic light controllers, CPU control units).

**Key Takeaways:**
- Flip-flops are the "atom"; registers, counters, and shift registers are "molecules" built from them.
- Anytime a circuit needs to "remember" something across clock cycles, flip-flops are involved.

---

## D.5 Counters

**Concept:**
A counter is a sequential circuit that cycles through a predefined sequence of states (usually representing numbers) each time it receives a clock pulse — literally "counting" pulses.

**Two major types:**

| Type | How it works | Speed | Complexity |
|---|---|---|---|
| **Asynchronous (Ripple) Counter** | Flip-flops are NOT all clocked together; output of one flip-flop drives the clock of the next | Slower (delay accumulates like ripple carry) | Simple to design |
| **Synchronous Counter** | ALL flip-flops share the SAME clock signal; next-state logic computed via combinational logic | Faster (all flip-flops change simultaneously) | More complex design (needs K-maps for each flip-flop input) |

**Example — Asynchronous 3-bit Binary Up Counter:**
- Uses 3 T flip-flops (T=1 always, so each toggles on its clock).
- FF0 toggles every clock pulse.
- FF1 toggles every time FF0 goes from 1→0 (i.e., clocked by FF0's output).
- FF2 toggles every time FF1 goes from 1→0.
- This naturally counts 000, 001, 010, ... 111, then rolls over.

**Modulus (MOD) of a counter:** Number of distinct states before it repeats. A 3-bit counter counting 0-7 is a **MOD-8** counter. For a MOD-N counter that isn't a power of 2, you need extra reset/feedback logic to force it back to 0 early.

**Key Takeaways:**
- Asynchronous = ripple (simple, slower); Synchronous = all-together (complex, faster).
- MOD-N counter needs ⌈log₂N⌉ flip-flops at minimum.
- Common GATE numerical: given a counter's ripple delay per flip-flop, compute max operating frequency (= 1 / total propagation delay).
- Non-power-of-2 MOD counters need extra gates to detect and force reset at the right count.

---

## D.6 Analysis of Sequential Circuits

**Concept:**
This is the REVERSE process of design: given an existing sequential circuit (its flip-flops and connecting logic), determine its behavior — i.e., derive its state table and state diagram.

**Step-by-step method:**
1. Write the **excitation equations** — expressions for each flip-flop's input (S,R/J,K/D/T) in terms of current state variables and external inputs, read directly off the circuit diagram.
2. Substitute these into each flip-flop's **characteristic equation** (from D.1) to get the **next-state equations**.
3. Build a **state table**: for every combination of current state + input, compute the next state using the next-state equations.
4. Convert the state table into a **state diagram**.

**Key Takeaways:**
- Analysis goes: Circuit → Excitation equations → Characteristic equations → State table → State diagram.
- This is the exact reverse of the Design process (D.3, D.7) — Design goes State diagram → Circuit.
- Common GATE question type: "given this flip-flop circuit, find the sequence of states it produces" — practice going circuit-to-table directly.

---

## D.7 Counter Design Using FSM

**Concept:**
This is the formal step-by-step procedure to DESIGN a counter (or any sequencing circuit) treating it as a Finite State Machine (FSM).

**Step-by-step Design Procedure:**
1. Draw the **state diagram** for the required counting sequence.
2. Convert to a **state table** listing current state, next state (for each input if any).
3. Decide the number of flip-flops needed (⌈log₂(number of states)⌉) and assign binary codes to each state.
4. Using the excitation table (D.2) of your chosen flip-flop type, determine the required flip-flop inputs for each state transition.
5. Use **K-maps** to derive minimized Boolean expressions for each flip-flop input in terms of the current state variables.
6. Draw the final circuit using these equations.

**Key Takeaways:**
- This is the master procedure — combines State Diagrams (D.3), Excitation Tables (D.2), and K-Maps (B.8) into one workflow.
- GATE frequently asks to derive the input equation (e.g., "find JA in terms of state variables") for a specific counter design — practice this pipeline end-to-end.
- Unused states (if number of states isn't a power of 2) become don't-cares in the K-map — helpful for further simplification, but check if the circuit must self-correct out of invalid states (a "lock-out" trap).

---

## D.8 Clocked Sequential Circuit Design

**Concept:**
This generalizes D.7 beyond just counters — it's the design procedure for ANY sequential circuit (not just simple counters) that responds to both a clock and external data inputs, such as sequence detectors or general controllers.

**Difference from Counter Design:** Counters have no external input (state depends only on current state), while general clocked sequential circuits have both **state** AND **external inputs** determining the next state and output. The design steps are otherwise identical to D.7, just with an extra input variable considered at every stage (state diagram arrows, state table columns, and K-maps).

**Two output models (important classification):**

| Model | Output depends on |
|---|---|
| **Moore Machine** | ONLY the current state (not the input directly) |
| **Mealy Machine** | Current state AND current input |

**Key Takeaways:**
- Same design pipeline as counters, but now includes external inputs affecting transitions.
- Moore = output depends on state only (output labeled ON the state circle); Mealy = output depends on state+input (output labeled ON the transition arrow).
- Mealy machines can react faster (same clock cycle) but Moore machines are more stable/predictable — GATE often asks to convert one to the other or count states needed for each model for a given sequence detector.

---

## D.9 Shift Registers

**Concept:**
A shift register is a chain of flip-flops connected so that data "shifts" from one flip-flop to the next on every clock pulse — like a bucket brigade passing bits down the line. Used for temporary storage and serial-to-parallel or parallel-to-serial data conversion.

**Types (classified by how data enters/exits):**

| Type | Input | Output | Description |
|---|---|---|---|
| **SISO** (Serial In Serial Out) | 1 bit at a time | 1 bit at a time | Data shifts in and out one bit per clock |
| **SIPO** (Serial In Parallel Out) | 1 bit at a time | All bits at once | Useful for serial-to-parallel conversion |
| **PISO** (Parallel In Serial Out) | All bits at once | 1 bit at a time | Useful for parallel-to-serial conversion |
| **PIPO** (Parallel In Parallel Out) | All bits at once | All bits at once | Acts like a simple register |

**How it works (basic SISO, n flip-flops):**
- On each clock pulse, the value stored in flip-flop i moves to flip-flop i+1.
- New serial input data enters flip-flop 0.
- It takes **n clock pulses** to fully shift an n-bit value through an n-bit shift register.

**Key Takeaways:**
- 4 types based on serial/parallel input and output combinations — memorize via the acronym pattern (first letter = input mode, third letter = output mode: SI-SO, SI-PO, PI-SO, PI-PO).
- An n-bit shift register needs n clock pulses to fully load/unload serially.
- Built from D flip-flops connected in series (output of one → input of next).

---

## D.10 Shift Register Counters

**Concept:**
These are special counters built by taking the output of a shift register and feeding it back to the input — creating a self-cycling pattern instead of needing separate counting logic. Two important variants: **Ring Counter** and **Johnson Counter**.

| Type | Feedback connection | Number of states (n flip-flops) | Pattern |
|---|---|---|---|
| **Ring Counter** | Output of LAST flip-flop fed directly back to input of FIRST | n states | Single 1 (or 0) circulates around the ring |
| **Johnson Counter (Twisted Ring)** | COMPLEMENT of last flip-flop's output fed back to first | 2n states | 1s "fill up" then "empty out," creating a smooth walking pattern |

**Key Takeaways:**
- Ring counter: n flip-flops → n usable states (one bit circulates).
- Johnson counter: n flip-flops → 2n usable states (double the states due to inverted feedback) — a very common "trick" numerical question.
- Both need to be initialized with a specific starting pattern (usually via a preset/clear) — they don't self-start into the correct sequence.

---

## D.11 Applications of Shift Registers

**Concept:**
Shift registers are used wherever data needs temporary storage with sequential bit access or format conversion:
- **Serial-to-parallel and parallel-to-serial data conversion** (e.g., in UART communication).
- **Delay lines** — delaying a signal by a fixed number of clock cycles.
- **Ring/Johnson counters** for generating sequential control signals.
- **Multiplication/Division circuits** — shifting bits left multiplies by 2, shifting right divides by 2 (in binary arithmetic).

**Key Takeaways:**
- Left shift by 1 bit = multiply by 2; Right shift by 1 bit = divide by 2 (integer division) — frequently tested conceptual point.
- Core use case: converting between serial (1 wire, slow, cheap) and parallel (many wires, fast, expensive) data formats.

---

## D.12 Ring Counter

**Concept (detailed, since it's listed separately):**
A ring counter is a shift register where the output of the last flip-flop connects directly back to the input of the first, with NO inversion. If initialized with a single 1 (rest 0s), that 1 simply "rotates" around the ring forever, one position per clock pulse.

**Example: 4-bit Ring Counter states (starting from 1000):**
```
1000 → 0100 → 0010 → 0001 → 1000 → (repeats)
```
This is a MOD-4 counter using 4 flip-flops (uses only 4 of the 16 possible states of 4 flip-flops — "wasteful" but decoding logic for each output is trivial, just read the flip-flop directly).

**Key Takeaways:**
- n-bit ring counter → n valid states, needs n flip-flops → less state-efficient than a binary counter (which gets 2ⁿ states from n flip-flops) but decoding each state needs NO extra gates (each flip-flop output directly indicates one state) — a classic "cost vs simplicity" tradeoff GATE tests.
- Must be initialized correctly (e.g., preset one flip-flop to 1, clear the rest) — if it powers up in an invalid pattern (e.g., two 1s, or all 0s), it may never self-correct.

---

## PART 3: Connect the Concepts (Mental Map)

Think of Digital Logic as a **pyramid built in 4 layers**, where each layer depends on the one below it:

```
LAYER 4: SEQUENTIAL CIRCUITS (memory + logic)
   Flip-Flops → Registers, Counters, Shift Registers, FSMs
   ↑ built using ↑
LAYER 3: COMBINATIONAL CIRCUITS (pure logic, no memory)
   Adders, Decoders, Multiplexers, Demultiplexers
   ↑ built using ↑
LAYER 2: BOOLEAN LOGIC / GATES (the grammar)
   Boolean Expressions → Truth Tables → K-Maps → Minimized circuits → Gates
   ↑ represented using ↑
LAYER 1: NUMBER SYSTEMS (the language)
   Decimal, Binary, Octal, Hex, Signed numbers, Fractions, Floating point
```

**How the layers connect:**

- **Number Systems → Logic:** Every input/output of a digital circuit is a binary number. Signed representation (2's complement) explains WHY adders can do subtraction using the same hardware (A.10, A.11 → C.1).
- **Logic → Combinational Circuits:** A truth table (B.7) is minimized via K-Map (B.8) into an SOP/POS expression (B.5), which is then physically built using gates (B.2) — this IS a combinational circuit (Group C). Decoders directly output minterms; Multiplexers implement any function given the right minterm mapping — both are just "packaged" ways of realizing Boolean expressions.
- **Combinational → Sequential:** A Full Adder (C.1) is combinational; add a flip-flop to REMEMBER a carry or a sum across cycles, and you move into sequential territory. Every sequential circuit = (some combinational logic for "what should happen next") + (flip-flops to remember it).
- **Sequential Circuit Design pipeline** ties EVERYTHING together: State Diagram (D.3) → Excitation Table of chosen flip-flop (D.2) → K-Map (B.8) to minimize the flip-flop input equations → build using gates (B.2) → connect to flip-flops (D.1) = final Counter/FSM circuit (D.5, D.7, D.8).
- **Counters and Shift Registers** are two DIFFERENT ways to use chained flip-flops: Counters change state based on counting logic; Shift Registers move data bit-by-bit; Ring/Johnson Counters (D.10, D.12) are a HYBRID — literally a shift register used AS a counter.

**One-line mental summary:** *Numbers are represented in binary → combined using Boolean logic → simplified using K-maps → built as gates → gates form combinational circuits (no memory) → combinational circuits + flip-flops (memory) form sequential circuits → sequential circuits form counters, registers, and FSMs, the building blocks of a real computer.*

---

## PART 4: GATE Perspective

**Most frequently asked concepts:**
- K-Map minimization (SOP/POS) — appears almost every year.
- Number system conversions and 2's complement arithmetic/overflow.
- Flip-flop excitation tables and sequential circuit analysis/design.
- MUX-based function implementation.
- Counter design (synchronous/asynchronous) and MOD-N counters.

**Easy / high-return concepts (master these first for guaranteed marks):**
- Number system conversions (A.1–A.6).
- Basic gates, truth tables, universal gates (B.1–B.3).
- Half adder / Full adder formulas (C.1).
- Basic flip-flop characteristic equations (D.1).

**Confusing / commonly mixed-up concepts:**
- SR vs JK flip-flop invalid/toggle states.
- MUX vs Decoder vs DEMUX (which is "many-to-one" vs "one-to-many").
- Moore vs Mealy machine output timing.
- Sign-magnitude vs 1's complement vs 2's complement ranges and zero representations.
- Ring counter vs Johnson counter state count (n vs 2n).

**Concepts that usually appear as NUMERICALS:**
- Number base conversions, binary fraction conversions.
- 2's complement arithmetic and overflow detection.
- Ripple carry adder delay / max frequency calculations.
- Counter MOD value / number of flip-flops needed.
- IEEE 754 floating-point encoding/decoding.
- K-Map minimization → count of literals/gates in final expression.

**Concepts that usually appear as CONCEPTUAL MCQs:**
- Universal gate properties, De Morgan's law applications.
- Moore vs Mealy differences.
- Flip-flop excitation table logic.
- Combinational vs sequential circuit identification.
- Don't-care usage in K-maps.

**Concepts most commonly used to build TRICKY questions:**
- K-Map edge-wrapping and corner grouping (easy to miss valid groups).
- Overflow detection in 2's complement addition.
- Non-power-of-2 MOD counters (lockout/self-correction of invalid states).
- Floating point special cases (denormalized numbers, infinity, NaN).
- Ripple counter timing/glitches vs synchronous counters.

**Most important formulas to remember:**
| Formula | For |
|---|---|
| Sum = A⊕B, Carry = AB | Half Adder |
| Sum = A⊕B⊕Cin, Cout = AB+BCin+ACin | Full Adder |
| Overflow = Cin(MSB) XOR Cout(MSB) | 2's complement overflow |
| Stored Exponent = Actual + Bias; Bias=2^(k-1)−1 | IEEE 754 |
| Q(next)=D ; Q(next)=T⊕Q ; Q(next)=JQ'+K'Q | Flip-flop characteristic equations |
| n-bit ring counter → n states; Johnson counter → 2n states | Shift register counters |

---

## PART 5: Memory Tricks

- **AND vs OR:** AND is like multiplication (anything × 0 = 0, needs ALL to be 1); OR is like addition (anything + 1 "wins," needs only ONE to be 1).
- **XOR:** "eXclusive" = "eXactly different." XOR = 1 when inputs disagree. XNOR = 1 when inputs agree ("Same-Same-NOR" → think of NOR blocking difference).
- **NAND/NOR universal:** Remember "**N**AND and **N**OR — **N**o other gates **N**eeded."
- **MUX vs DEMUX vs Decoder:**
  - **MUX** = "Many choose one" (funnel — many inputs, select picks one to output).
  - **DEMUX** = "One chooses many" (sprinkler — one input, select decides which output gets it).
  - **Decoder** = "Address finder" — turns a binary code into "which single line is active," same shape as DEMUX without a data input (or DEMUX = Decoder + data-as-enable).
- **Gray Code K-map order:** Remember "00, 01, 11, 10" as **"0-0, 0-1, then flip the FIRST digit last"** — only ONE bit ever changes step to step, unlike normal counting order (00,01,10,11) where 2 bits can flip.
- **SR flip-flop forbidden state:** "**S**ame **R**equest (S=1,R=1) = **S**ystem **R**efuses" — invalid.
- **JK fixes SR:** "**J**ust **K**eep going" — J=K=1 means toggle, no forbidden state.
- **2's Complement shortcut:** "Copy till the first 1, flip the rest" (from LSB side).
- **Overflow rule:** "Same sign in, different sign out = trouble" (overflow only happens adding same-signed numbers).
- **Ring vs Johnson Counter:** "Ring = n states (simple loop), Johnson = 2n states (twisted, doubled)" — remember Johnson has a **twist** (inverted feedback) which **doubles** the states.
- **Bias formula:** "half the range, minus one" → 2^(k-1) − 1. For 8-bit exponent: half of 256 = 128, minus 1 = **127**.

---

## PART 6: One-Page Revision Sheet

### Number Systems
- Bases: Binary(2), Octal(8), Decimal(10), Hex(16). Octal digit=3 bits, Hex digit=4 bits.
- Any base→Decimal: Σ(digit × base^position). Decimal→base: repeated division (integer part, read bottom-up), repeated multiplication (fraction part, read top-down).
- Signed reps: Sign-Magnitude & 1's Complement → two zeros, range ±(2^(n-1)-1). **2's Complement** → one zero, range −2^(n-1) to +2^(n-1)−1 (used by real computers).
- 2's complement shortcut: keep bits till first 1 (from LSB) same, flip rest.
- Subtraction: A−B = A + 2'sComplement(B); discard final carry-out.
- **Overflow** = Carry-in to MSB XOR Carry-out of MSB; only occurs adding same-signed numbers.
- IEEE 754: Value=(-1)^S × 1.M × 2^(E-bias). Single: 1+8+23 bits, bias=127. Double: 1+11+52 bits, bias=1023. Exponent all-0/all-1 = reserved (zero/denorm, infinity/NaN).

### Boolean Logic & Minimization
- AND=all 1s→1; OR=any 1→1; NOT=flip. XOR=1 if inputs differ; XNOR=1 if same.
- NAND, NOR = **universal gates** (can build any circuit alone).
- De Morgan's: (A+B)'=A'B' ; (AB)'=A'+B'.
- SOP = OR of AND terms (built from **minterms**, Σm — rows where F=1); POS = AND of OR terms (built from **maxterms**, ΠM — rows where F=0). Minterm set + Maxterm set = complementary, cover all rows.
- K-Map: label rows/cols in **Gray code** (00,01,11,10). Group 1s in powers of 2, as large as possible, wraparound allowed. Changing variables drop out; constant variables remain.
- Don't-cares (X): use only if it helps enlarge a group.

### Combinational Circuits
- Half Adder: Sum=A⊕B, Carry=AB. Full Adder: Sum=A⊕B⊕Cin, Cout=AB+BCin+ACin (majority).
- Ripple Carry Adder delay = n × (1 full adder delay).
- Decoder: n inputs→2ⁿ outputs, ONE active output = one minterm. Decoder+OR = any SOP function.
- MUX: 2ⁿ inputs→1 output, n select lines choose which input passes through. "Many→one."
- DEMUX: 1 input→2ⁿ outputs, n select lines choose destination. "One→many."

### Sequential Circuits
- Flip-flop equations: SR: Q'=S+R'Q (S=R=1 forbidden); JK: Q'=JQ'+K'Q (J=K=1→toggle); D: Q'=D; T: Q'=T⊕Q.
- Excitation table shortcuts: D always = Q(next) directly; JK has most don't-cares (easiest minimization).
- Design pipeline: State Diagram → State Table → Excitation Table lookup → K-map minimize inputs → draw circuit.
- Moore: output depends on STATE only. Mealy: output depends on state + input (can react same cycle).
- Counters: Asynchronous (ripple, simple, slow) vs Synchronous (common clock, complex, fast). MOD-N needs ⌈log₂N⌉ flip-flops minimum; non-power-of-2 needs reset/feedback logic.
- Shift registers: SISO/SIPO/PISO/PIPO — first letter=input mode, third=output mode. n-bit register needs n clocks to fully shift serially.
- Ring Counter: n flip-flops → n states (1 circulates, no inversion). Johnson Counter: n flip-flops → 2n states (inverted feedback, "twisted").
- Shift left = ×2; shift right = ÷2 (binary).

### Common Traps Checklist
- [ ] MSB/LSB direction mixed up.
- [ ] K-map drawn in binary order instead of Gray code order.
- [ ] Forgot K-map wraparound (edges & corners are adjacent).
- [ ] SR=1,1 treated as valid instead of forbidden.
- [ ] Confused MUX (many→one) with DEMUX/Decoder (one→many).
- [ ] Overflow checked on mixed-sign addition (impossible — only same-sign can overflow).
- [ ] Forgot implicit leading 1 in IEEE 754 mantissa.
- [ ] Ring counter states (n) confused with Johnson counter states (2n).
- [ ] Fractional decimal→binary conversion direction (top-down) confused with integer conversion (bottom-up).

---

*End of notes. Good luck with your GATE preparation!*