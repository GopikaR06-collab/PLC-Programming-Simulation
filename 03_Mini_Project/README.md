# Object Detection Conveyor System

## 1. Project Overview

The Object Detection Conveyor System is a PLC-based industrial automation project developed using Ladder Logic.
The system controls a conveyor motor using START and STOP push buttons. An object detection sensor monitors the conveyor and automatically stops the motor when an object is detected. A warning lamp provides a visual indication of object detection.

## 2. Problem Statement

Manual monitoring of conveyor systems can be difficult in industrial environments. This project aims to automate conveyor operation using PLC programming and sensor-based control to improve monitoring and operational efficiency.

## 3. Required Inputs

| Input | Address | Function |
|---|---|---|
| START | %IX0.0 | Starts the conveyor |
| STOP | %IX0.1 | Stops the conveyor |
| OBJECT_SENSOR | %IX0.2 | Detects objects |

## 4. Required Outputs

| Output | Address | Function |
|---|---|---|
| CONVEYOR_MOTOR | %QX0.0 | Controls the conveyor motor |
| WARNING_LAMP | %QX0.1 | Indicates object detection |

## 5. Internal Variable

| Variable | Address | Function |
|---|---|---|
| RUN_CMD | %M0.0 | Maintains the conveyor running command |

## 6. Ladder Logic Program

The program consists of three rungs.

### Rung 1 – START/STOP Control
- Uses START and STOP push buttons.
- Implements a self-holding (latching) circuit using RUN_CMD.
- Maintains the running command after releasing START.
- Resets the running command when STOP is pressed.

### Rung 2 – Conveyor Motor Control
- Uses RUN_CMD and OBJECT_SENSOR contacts.
- The motor runs when RUN_CMD is ON and OBJECT_SENSOR is OFF.
- The motor stops when an object is detected.

### Rung 3 – Warning Lamp Control
- Uses the OBJECT_SENSOR input.
- The warning lamp turns ON when an object is detected.
- The warning lamp turns OFF when the object is removed.

## 7. Project Screenshots

### 7.1 Complete Ladder Logic Diagram

The complete three-rung PLC Ladder Logic program showing START/STOP control, conveyor motor control, and object detection warning.

<img width="450" height="204" alt="Screenshot 2026-12-08 202044" src="https://github.com/user-attachments/assets/415c5463-a401-4ad5-b987-004f5726ea1b" />

### 7.2 Conveyor Motor Running

Simulation showing the conveyor motor running when the START command is activated and no object is detected.

<img width="959" height="397" alt="Screenshot 2026-12-08 202333" src="https://github.com/user-attachments/assets/d77f10a1-e309-4f03-b6ee-e635bcd4d9c5" />

### 7.3 Object Detection

Simulation showing the object detection sensor activated, conveyor motor stopped, and warning lamp turned ON.

<img width="959" height="412" alt="Screenshot 2026-12-08 203010" src="https://github.com/user-attachments/assets/f46b3120-de47-4a14-bd8b-bcc9bd43bb51" />

### 7.4 Conveyor Stopped

Simulation showing the conveyor stopped after the STOP push button is pressed.

<img width="959" height="404" alt="Screenshot 2026-12-08 203144" src="https://github.com/user-attachments/assets/4a4961ca-3686-431d-a2db-203e74d07fd6" />

## 8. Software and Tools Used
- Autonomy Edge
- OpenPLC
- Ladder Diagram (LD)

## 9. Expected Working

1. Press START to turn ON the conveyor motor.
2. Release START; the conveyor continues running.
3. When an object is detected, the conveyor motor stops and the warning lamp turns ON.
4. When the object is removed, the warning lamp turns OFF and the conveyor resumes.
5. Press STOP to stop the conveyor.

## 10. Expected Simulation Results

| Test Condition | RUN_CMD | Motor | Warning Lamp |
|---|---|---|---|
| Initial condition | OFF | OFF | OFF |
| START pressed | ON | ON | OFF |
| START released | ON | ON | OFF |
| Object detected | ON | OFF | ON |
| Object removed | ON | ON | OFF |
| STOP pressed | OFF | OFF | OFF |

## 11. Project Files

This folder contains:
- PLC project export (JSON)
- PLC program files
- Three-rung Ladder Logic diagram
- Simulation screenshots

## 12. Conclusion

The Object Detection Conveyor System demonstrates PLC-based industrial automation using Ladder Logic. It combines START/STOP control, a self-holding circuit, object detection, automatic motor control, and warning indication.

This project provides practical experience in PLC programming, input/output addressing, ladder logic design, and simulation testing.

---

**Project Category:** Industrial Automation  
**Programming Language:** Ladder Diagram (LD)
