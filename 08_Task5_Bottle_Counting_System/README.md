# ⚙️PLC Automatic Bottle Counting System

<p align="center">
  <img src="https://img.shields.io/badge/PLC-Programming-blue?style=for-the-badge" alt="PLC Programming" />
  <img src="https://img.shields.io/badge/CODESYS-Ladder%20Logic-orange?style=for-the-badge" alt="CODESYS Ladder Logic" />
  <img src="https://img.shields.io/badge/Bottle-Counting-purple?style=for-the-badge" alt="Bottle Counting" />
  <img src="https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge" alt="Completed" />
</p>

---

## 1. 📌 Project Overview

This task demonstrates the implementation of an **Automatic Bottle Counting System** using PLC Ladder Logic in CODESYS.

The system uses a bottle sensor to detect bottles moving along a conveyor. A CTU counter counts the detected bottles. When the count reaches ten, the full indicator turns ON. The conveyor can also be controlled using START and STOP buttons, while RESET clears the counter.

## 2. 🎯 Objective

- Implement automatic bottle counting using a CTU counter.
- Control a conveyor motor using START and STOP buttons.
- Detect bottles using a sensor input.
- Activate an indicator when ten bottles are counted.
- Reset the counter and indicator when required.

## 3. ⚙️ Input Variables

| Variable | Description |
|---|---|
| `StartButton` | Starts the conveyor system |
| `StopButton` | Stops the conveyor system |
| `ResetButton` | Resets the bottle counter |
| `BottleSensor` | Detects bottles passing through the conveyor |

## 4. 💡 Output / Internal Variables

| Variable | Description |
|---|---|
| `ConveyorMotor` | Controls the conveyor motor |
| `FullIndicator` | Indicates that ten bottles have been counted |
| `SystemRunning` | Maintains the conveyor running state |
| `CountEnable` | Enables bottle counting |
| `BottleCounter` | CTU counter instance |

## 5. 🔧 Function Block Configuration

**CTU – Count Up Counter**

| Parameter | Configuration |
|---|---|
| CU | `CountEnable` |
| RESET | `ResetButton` |
| PV | `10` |
| Q | `FullIndicator` |
| CV | Internal counter value |

## 6. 🪜 Ladder Logic Explanation

**Rung 1 – START/STOP Latching**

The START button activates the conveyor system. The `SystemRunning` variable maintains the running state after the START button is released. Pressing STOP disables the system.

**Rung 2 – Conveyor Motor Control**

The conveyor motor operates whenever `SystemRunning` is TRUE.

**Rung 3 – Bottle Detection Enable**

Bottle counting is enabled only when the conveyor system is running and the bottle sensor detects a bottle.

**Rung 4 – Bottle Counting**

The CTU counter increments by one for every rising edge of the bottle sensor signal while counting is enabled.

**Rung 5 – Full Indicator**

When the counter reaches ten bottles, the CTU output Q becomes TRUE and activates the `FullIndicator`.

## 7. 📸 Project Screenshots

### Complete Bottle Counting Program

<img width="736" height="369" alt="Task5_BottleCounter_Program" src="https://github.com/user-attachments/assets/dcb868dc-a229-4355-8eac-bb73b166fe69" />

### Counter Reaches 10 Bottles

<img width="958" height="505" alt="Task5_Bottle_Count10" src="https://github.com/user-attachments/assets/b6ada90f-dd6b-483a-b3e9-dc60a3400977" />

### Counter Reset

<img width="959" height="332" alt="Task5_Bottle_Reset" src="https://github.com/user-attachments/assets/54e5edde-48b9-42f2-ae4f-faf9144c7de3" />

## 8. 🖥️ Software Used

- CODESYS Development System V3.5
- CODESYS Control Win V3 x64
- Ladder Diagram (LD)
- CTU Counter Function Block

## 9. 🔄 Expected Working

1. Press START to activate the conveyor motor.
2. The system remains running after START is released.
3. The bottle sensor detects bottles passing along the conveyor.
4. Each detected bottle increments the counter by one.
5. When ten bottles are counted, the full indicator turns ON.
6. Press STOP to stop the conveyor motor.
7. Press RESET to clear the counter and turn OFF the full indicator.

## 10. 🧪 Simulation Results

| Test Case | Expected Result | Status |
|---|---|---|
| Press START | Conveyor motor ON | ✅ Passed |
| Bottle sensor detects a bottle | Counter increments | ✅ Passed |
| Counter reaches 10 | Full indicator ON | ✅ Passed |
| Press STOP | Conveyor motor OFF | ✅ Passed |
| Press RESET | Counter = 0, indicator OFF | ✅ Passed |

## 11. 📁 Project Files

- `Task5_BottleCounter_Program.png`
- `Task5_Bottle_Count10.png`
- `Task5_Bottle_Reset.png`
- `Task5_Bottle_Counting_System.xml`

## 12. 🏁 Conclusion

The Automatic Bottle Counting System was successfully implemented and simulated using CODESYS Ladder Logic.

The system controls the conveyor motor, detects and counts bottles, activates the full indicator when ten bottles are counted, and resets the counter when required.

---
