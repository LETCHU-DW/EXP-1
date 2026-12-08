## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** | LAKSHMI NARASIMAN K | **Reg. No.:** |212225230146  |
|---|---|---|---|
| **Date:** |13/10/2026 | **Batch / Section:** | 26OD2248|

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

<img width="960" height="1280" alt="image" src="https://github.com/user-attachments/assets/e1334eaa-2917-4559-afed-6f67bb8889be" />

**Figure 1:** KVL verification circuit

### B. KCL circuit diagram

<img width="960" height="1280" alt="image" src="https://github.com/user-attachments/assets/c0ae78e5-b412-4dac-a47b-b82ae93318ca" />

**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

<img width="893" height="442" alt="image" src="https://github.com/user-attachments/assets/d861fefc-d6c8-49e3-af62-56849e0eca06" />

**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation

<img width="908" height="435" alt="image" src="https://github.com/user-attachments/assets/2e5c004c-ce6c-47d5-adb1-c094462c0e76" />

**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

<img width="1280" height="960" alt="image" src="https://github.com/user-attachments/assets/a3b7b170-354a-4d01-a3ef-fbbe6f693398" />


### B. KCL – Current measurements

<img width="1280" height="960" alt="image" src="https://github.com/user-attachments/assets/1881a365-3d62-4562-8ebb-dcabde83a977" />


## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

<img width="960" height="1280" alt="image" src="https://github.com/user-attachments/assets/c1e8a2b6-c6b3-46fc-882b-2045b4fb8c19" />
<img width="960" height="1280" alt="image" src="https://github.com/user-attachments/assets/89f2e763-3f1d-44f4-b2a5-f22301e483ed" />

**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

<img width="1280" height="960" alt="image" src="https://github.com/user-attachments/assets/12380aa1-e9e5-40d3-9f95-327672d50efa" />
<img width="960" height="1280" alt="image" src="https://github.com/user-attachments/assets/a97d9b94-75c4-4320-be23-0bf3c635255b" />

**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
