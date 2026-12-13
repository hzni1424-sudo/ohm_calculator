# Ohm's Law & Electrical Power Calculator

## 1. Engineering Problem & Discipline
* **Engineering Discipline:** Electrical Engineering.
* **Problem Description:** Calculate the voltage drop across a resistive load and the electrical power dissipated by the resistor based on the supplied electric current and resistance values.
* **Inputs:**
  1. Electric Current ($I$) in Amperes ($\text{A}$).
  2. Electrical Resistance ($R$) in Ohms ($\Omega$).
* **Outputs:**
  1. Electrical Voltage ($V$) in Volts ($\text{V}$).
  2. Electrical Power ($P$) in Watts ($\text{W}$).

---

## 2. Methodology, Equations & How to Run
* **Equations Used:**
  * Ohm's Law: $V = I \times R$
  * Electrical Power Law: $P = V \times I$
* **How the Program Works:** The program passes the input values ($I$ and $R$) into `analyze_circuit`, which first calls `validate_inputs` to ensure both inputs are positive numeric values within safe engineering limits ($0 < I \le 1000\text{ A}$ and $0 < R \le 10^6\text{ }\Omega$). It then computes voltage and power using dedicated functions and returns rounded results with their respective SI units.
* **How to Run:** Requires **Python 3** (standard library only). Run via terminal using the command: `python ohm_calculator.py`

---

## 3. Execution Examples & Verification (Manual vs. Program Output)

### Example 1:
* **Inputs:** $I = 2.0\text{ A}$, $R = 10.0\text{ }\Omega$
* **Expected Manual Result:** $V = 2.0 \times 10.0 = 20.0\text{ V}$, $P = 20.0 \times 2.0 = 40.0\text{ W}$
* **Program Output:** Exact match (`20.0 V` and `40.0 W`).

### Example 2:
* **Inputs:** $I = 0.5\text{ A}$, $R = 100.0\text{ }\Omega$
* **Expected Manual Result:** $V = 0.5 \times 100.0 = 50.0\text{ V}$, $P = 50.0 \times 0.5 = 25.0\text{ W}$
* **Program Output:** Exact match (`50.0 V` and `25.0 W`).

### Saved Console Output:
> Example 1 -> Voltage: 20.0 V | Power: 40.0 W
>
> Example 2 -> Voltage: 50.0 V | Power: 25.0 W
>
> Invalid Input Test (-5.0 A, 10.0 Ohms) -> Error: Current and resistance must be greater than zero (negative and zero values rejected).
>
> Invalid Input Test (0.0 A, 10.0 Ohms) -> Error: Current and resistance must be greater than zero (negative and zero values rejected).
>
> Invalid Input Test (1500.0 A, 10.0 Ohms) -> Error: Input out of bounds (Max allowed: 1000 A for current, 1 MOhm for resistance).

---

## 4. Limitations & Assumptions
* **Assumptions:** Assumes a steady-state Direct Current (DC) circuit with an ideal, linear ohmic resistor, neglecting wire resistance and temperature variations.
* **Limitations:** Does not support Alternating Current (AC) circuits, reactive components (capacitors and inductors), or input values exceeding the defined operational limits ($I > 1000\text{ A}$ or $R > 1\text{ M}\Omega$).
