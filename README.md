# Digital Logic Design using Logisim

A collection of fundamental and intermediate combinational logic circuits designed, simulated, and verified from scratch using **Logisim**. This repository explores different architectural implementations—comparing gate-level designs with multiplexer and decoder-based realizations.

---

## Circuits Included

### 1. 2-to-4 Line Decoder
* **Implementation:** Gate-level minterm logic (`AND` + `NOT` gates) verified side-by-side against Logisim's built-in Decoder block.
* **Source File:** [`Decoder.circ`](./Decoder.circ)

![2-to-4 Decoder Circuit](./Decoder%20circuit%20diagram%20img.png)

---

### 2. Full Adder & Full Subtractor using 3:8 Decoders
* **Implementation:** Realizes Sum/Carry ($\sum m(1,2,4,7)$, $\sum m(3,5,6,7)$) and Difference/Borrow outputs by combining decoded minterms via `OR` gates.
* **Source File:** [`Full adder and substractor using Decoder.circ`](./Full%20adder%20and%20substractor%20using%20Decoder.circ)

![Full Adder and Subtractor using Decoder](./Full%20Substractor%20using%20decoder%20circuit%20diagram%20img.png)

---

### 3. Full Adder & Full Subtractor using 4:1 Multiplexers
* **Implementation:** Data-selector logic mapping inputs $B$ and $C_{in}$ (or $B_{in}$) to select lines and deriving data inputs ($0, 1, A, \overline{A}$).
* **Source File:** [`Full adder and substractor using Mux.circ`](./Full%20adder%20and%20substractor%20using%20Mux.circ)

![Full Adder and Subtractor using MUX](./Full%20Substractor%20and%20Adder%20using%20MUX%20Circuit%20Diagram.png)

---

## How to Run
1. Download and install [Logisim](http://www.cburch.com/logisim/) (or Logisim-evolution).
2. Clone this repository or download any `.circ` file.
3. Open the file in Logisim and use the **Poke Tool** (hand icon) to toggle input pins and observe live signal propagation.
