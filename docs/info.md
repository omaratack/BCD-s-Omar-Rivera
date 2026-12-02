<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works
This project implements a 1-bit binary adder and a 1-bit magnitude comparator using pure combinational logic gates (XOR, AND, and NOT). It takes two 1-bit binary inputs (`A` and `B`) and simultaneously calculates their arithmetic sum, carry-out, and magnitude relationship:

- **Sum (`S`):** Computed using an XOR gate ($S = A \oplus B$).
- **Carry (`C`):** Computed using an AND gate ($C = A \cdot B$).
- **Equal (`A = B`):** Computed by inverting the Sum output with a NOT gate ($\overline{A \oplus B}$).
- **Greater than (`A > B`):** Computed using an AND gate with `A` and inverted `B` ($A \cdot \overline{B}$).
- **Less than (`A < B`):** Computed using an AND gate with inverted `A` and `B` ($\overline{A} \cdot B$).

## How to test
1. Set the two input switches (`A` and `B`) to test all four possible binary combinations (`00`, `01`, `10`, and `11`).
2. Observe the five output LEDs to verify the results against the truth table:
   - **`0, 0`:** `A = B` turns ON; all other outputs remain OFF.
   - **`0, 1`:** `Sum` and `A < B` turn ON.
   - **`1, 0`:** `Sum` and `A > B` turn ON.
   - **`1, 1`:** `Carry` and `A = B` turn ON.

## External hardware

L- 2x Slide switches or DIP switches (for inputs `A` and `B`)
- 5x LEDs with current-limiting resistors (to display `Sum`, `Carry`, `A = B`, `A > B`, and `A < B`)
