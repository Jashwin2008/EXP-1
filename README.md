## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:Jashwin G** |  | **Reg. No.:26019238** |  |
|---|---|---|---|
| **Date:30.11.26** | | **Batch / Section:26ODJ166** | |

---

## AIM

a. To verify Kirchhoff's Voltage Law (KVL) for the given circuit.

b. To verify Kirchhoff's Current Law (KCL) for the given circuit.

## APPARATUS REQUIRED

| S. No. | Component | Range / Rating | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Resistor | 1 kΩ | 3 |
| 2 | DC Voltmeter | 0–30 V | 3 |
| 3 | DC Ammeter | 0–0.2 A | 3 |
| 4 | Breadboard | — | 1 |
| 5 | Regulated Power Supply (RPS) | 0–30 V | 1 |
| 6 | Connecting wires | As required | As required |
| 7 | Simulation software | Proteus Design Suite | 1 |

## THEORY

**Kirchhoff's Voltage Law (KVL):** The algebraic sum of all voltage rises and voltage drops around any closed loop in an electrical circuit is zero.

**Kirchhoff's Current Law (KCL):** The algebraic sum of currents at any node is zero. In other words, the total current entering a node is equal to the total current leaving the node.

## PROCEDURE

### A. Verification of KVL

1. Connect the circuit as shown in the KVL circuit diagram.
2. Ensure that the RPS output is set to zero volts before switching it on.
3. Check that all meters are correctly connected and set to their zero positions.
4. Switch on the RPS and gradually set the required input voltage within the specified range.
5. Measure and record the voltage across each resistor using the voltmeters.
6. Repeat the measurements for different input-voltage values and tabulate the readings.

### B. Verification of KCL

7. Connect the circuit as shown in the KCL circuit diagram.
8. Ensure that the RPS output is set to zero volts before switching it on.
9. Check that all meters are correctly connected and set to their zero positions.
10. Switch on the RPS and gradually set the required input voltage within the specified range.
11. Measure and record the current in each branch using the ammeters.
12. Repeat the measurements for different input-voltage values and tabulate the readings.

## CIRCUIT DIAGRAMS

### A. KVL circuit diagram

<img width="307" height="171" alt="Screenshot 2026-11-30 095759" src="https://github.com/user-attachments/assets/8134332b-7280-4ba1-b51c-a2bd1d66d1b2" />


**Figure 1:** KVL verification circuit

### B. KCL circuit diagram

<img width="274" height="248" alt="Screenshot 2026-11-30 095820" src="https://github.com/user-attachments/assets/4470b5a7-1530-47fc-b055-41bbaeadb67a" />


**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

<img width="335" height="263" alt="Screenshot 2026-11-30 102731" src="https://github.com/user-attachments/assets/469146d2-8be1-4b38-a391-df22be4bab6b" />


**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation

<img width="418" height="218" alt="Screenshot 2026-11-30 102741" src="https://github.com/user-attachments/assets/b389c22c-1faa-4d4c-8038-f1c6c78c84e8" />


**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

| S. No. | Supply voltage Vs (V) | VR1 (V) | VR2 (V) | VR3 (V) | VR1 + VR2 + VR3 (V) |
|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoritical | 100 |16.68v  | 27.3v | 55.6v| 100.05v|
| Practical | 100| 16.7v|27.8v |55.6v |100.1v |

### B. KCL – Current measurements

| S. No. | Supply voltage Vs (V) | Total current It (A) | Branch current I1 (A) | Branch current I2 (A) | Branch current I3 (A) | I1 + I2 + I3 (A) |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoritical |+1.58A |1.05A |0.53A |52.63V | | |
| Practical |1.58A |1.05A |0.53A |52.63V | | |

## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

<img width="390" height="247" alt="Screenshot 2026-11-30 103518" src="https://github.com/user-attachments/assets/fc161c74-0a1e-45a8-a2e9-5a0fc90326a8" />


**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

<img width="373" height="208" alt="Screenshot 2026-11-30 103526" src="https://github.com/user-attachments/assets/7cd18c62-7d71-4860-9243-4f1b11be1d14" />


**Figure 6:** KCL calculation

## RESULT

Thus, the given circuit , kirchhoff's law a)KVL and b)KCL has been verified
