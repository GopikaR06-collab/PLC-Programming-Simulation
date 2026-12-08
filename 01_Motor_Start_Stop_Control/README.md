# PLC-Based Motor START/STOP Control Using Ladder Logic

## 1. Project Overview

This project demonstrates a basic PLC-based motor control system developed using Ladder Logic.

The system uses START and STOP push buttons to control a motor. A self-holding (latching) circuit is implemented to keep the motor running even after the START button is released.

## 2. Problem Statement

Manual motor operation requires continuous control by an operator. This project aims to implement a simple automated motor control system using PLC Ladder Logic, allowing the motor to start, remain ON, and stop using push-button inputs.

## 3. Required Inputs

| Input | Address | Function |
|---|---|---|
| START | %IX0.0 | Starts the motor |
| STOP | %IX0.1 | Stops the motor |

## 4. Required Output

| Output | Address | Function |
|---|---|---|
| MOTOR | %QX0.0 | Controls motor operation |

## 5. Ladder Logic Program

The program uses:
- Normally Closed (NC) contact for STOP.
- Normally Open (NO) contact for START.
- Normally Open (NO) MOTOR holding contact.
- MOTOR output coil.

The START contact and MOTOR holding contact are connected in parallel, with the STOP contact in series.

### Ladder Diagram

<img width="959" height="459" alt="Screenshot 2026-12-08 105612" src="https://github.com/user-attachments/assets/138ce07c-62df-4ab4-aba6-324bfa89c9a8" />

## 6. Working Explanation

1. Initially, the motor remains OFF.
2. When the START button is pressed, the MOTOR coil is energized.
3. The MOTOR holding contact closes and maintains the circuit even after START is released.
4. When the STOP button is pressed, the NC contact opens and interrupts the circuit.
5. The MOTOR coil is de-energized and the motor turns OFF.
6. Releasing STOP does not restart the motor. START must be pressed again.

## 7. Simulation and Testing

The program was developed and simulated using the OpenPLC-compatible environment in Autonomy Edge.

### Test Results

| Test Condition | START | STOP | MOTOR |
|---|---|---|---|
| Initial condition | FALSE | FALSE | OFF |
| START pressed | TRUE | FALSE | ON |
| START released | FALSE | FALSE | ON |
| STOP pressed | FALSE | TRUE | OFF |
| STOP released | FALSE | FALSE | OFF |

## 8. Simulation Screenshots

### 8.1 Initial Condition – Motor OFF

<img width="959" height="459" alt="Screenshot 2026-12-08 105612" src="https://github.com/user-attachments/assets/8e3e71c6-c657-4a7a-b8e0-0ca1cecc57c8" />

### 8.2 Motor ON – After START

<img width="959" height="408" alt="Screenshot 2026-12-08 111916" src="https://github.com/user-attachments/assets/01f7101a-cfbf-4d00-89b3-c3051b026ab5" />

### 8.3 Motor OFF – After STOP

<img width="959" height="415" alt="Screenshot 2026-12-08 112004" src="https://github.com/user-attachments/assets/aa5a7def-33e2-4b16-b537-251213dd4e47" />

## 9. Software and Tools Used

- Autonomy Edge
- OpenPLC
- Ladder Diagram (LD)

## 10. Conclusion

The PLC-based motor START/STOP control system was implemented using Ladder Logic. The self-holding mechanism allows the motor to remain ON after releasing the START button, while pressing STOP interrupts the circuit and switches the motor OFF.

This project helped develop practical understanding of PLC programming, input/output addressing, contact operations, and self-holding circuits.

---

**Project Category:** Industrial Automation  
**Programming Language:** Ladder Diagram (LD)
