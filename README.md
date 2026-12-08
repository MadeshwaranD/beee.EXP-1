<img width="1600" height="551" alt="image" src="https://github.com/user-attachments/assets/3fcd03ed-bed8-45b2-8f8e-8ba577dd2356" />## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS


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

<img width="1600" height="1484" alt="image" src="https://github.com/user-attachments/assets/a62c76af-9180-4150-944a-551842ac851d" />


**Figure 1:** KVL verification circuit

### B. KCL circuit diagram

<img width="1600" height="1484" alt="image" src="https://github.com/user-attachments/assets/4de939c3-a20b-41e7-86e5-2a9263d52f0b" />


**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

<img width="841" height="697" alt="exp1 kvl" src="https://github.com/user-attachments/assets/5e0e0c1a-883f-4885-8020-dfe490770079" />


**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation

<img width="1151" height="635" alt="exp 2 kcl" src="https://github.com/user-attachments/assets/ee12ee92-9c65-497f-8549-212d639198ea" />


**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

<img width="1599" height="414" alt="image" src="https://github.com/user-attachments/assets/661fc348-5f1f-4fec-9676-cff2614402dd" />

### B. KCL – Current measurements

<img width="1600" height="450" alt="image" src="https://github.com/user-attachments/assets/2d73aabd-851f-4914-b06b-95136a5d8791" />

## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

<img width="1600" height="551" alt="image" src="https://github.com/user-attachments/assets/5b173208-ecec-4014-8228-2fa4f045968d" />
<img width="1599" height="957" alt="image" src="https://github.com/user-attachments/assets/c4a4f43a-26b5-4083-a0ef-0575141966fc" />

**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

<img width="1600" height="1529" alt="image" src="https://github.com/user-attachments/assets/33be81fd-e0a9-4a89-abb4-0b70e0750c03" />
<img width="1600" height="968" alt="image" src="https://github.com/user-attachments/assets/0904308c-0c2b-42e4-a6d1-52fc304cc930" />

**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
