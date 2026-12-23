# 🏭 PLC Batch Processing System – Counter & Timer

<p align="center">
  <img src="https://img.shields.io/badge/PLC-Programming-blue?style=for-the-badge" alt="PLC Programming" />
  <img src="https://img.shields.io/badge/CODESYS-Ladder%20Logic-orange?style=for-the-badge" alt="CODESYS Ladder Logic" />
  <img src="https://img.shields.io/badge/Batch-System-purple?style=for-the-badge" alt="Batch System" />
  <img src="https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge" alt="Completed" />
</p>

---

## 1. 📌 Project Overview

This task demonstrates the implementation of a **PLC-based Batch Processing System** using Ladder Logic in CODESYS.

The system starts when the START button is pressed. A sensor detects objects and counts them using a CTU counter. When the count reaches five objects, a TON timer starts. After three seconds, the batch-complete indicator turns ON.

## 2. 🎯 Objective

- Implement a START and RESET control system.
- Count objects using a CTU counter.
- Enable counting only when the system is running.
- Start a timer when the required batch count is reached.
- Activate the batch-complete indicator after three seconds.
- Reset the system to its initial condition.

## 3. ⚙️ Input Variables

| Variable | Description |
|---|---|
| `StartButton` | Starts the batch processing system |
| `Sensor` | Detects incoming objects |
| `ResetButton` | Resets the complete system |

## 4. 💡 Output / Internal Variables

| Variable | Description |
|---|---|
| `BatchComplete` | Indicates batch completion |
| `SystemEnabled` | Maintains the system running state |
| `CountEnable` | Enables object counting |
| `ObjectCounter` | CTU counter instance |
| `BatchTimer` | TON timer instance |

## 5. 🔧 Function Block Configuration

**CTU – Count Up Counter**

| Parameter | Configuration |
|---|---|
| CU | `CountEnable` |
| RESET | `ResetButton` |
| PV | `5` |
| CV | Internal counter value |

**TON – On-Delay Timer**

| Parameter | Configuration |
|---|---|
| IN | `ObjectCounter.Q` |
| PT | `T#3s` |
| Q | `BatchComplete` |

## 6. 🪜 Ladder Logic Explanation

**Rung 1 – START/RESET Latching**

The START button activates the system. The `SystemEnabled` variable maintains the running state even after the START button is released. The RESET button disables the system.

**Rung 2 – Counting Enable**

The system must be enabled and the sensor must detect an object for counting to occur.

**Rung 3 – Object Counting**

The CTU counter increments for every rising edge of the sensor signal. When the count reaches five, its Q output becomes TRUE.

**Rung 4 – Batch Completion Timer**

The TON timer starts when the counter reaches five. After three seconds, the `BatchComplete` indicator turns ON.

## 7. 📸 Project Screenshots

### Complete Batch System Program

<img width="955" height="419" alt="Task4_BatchSystem_Program" src="https://github.com/user-attachments/assets/106af5e4-3613-40df-91c3-25c9fecb93b3" />

### Counter Reaches 5 Objects

<img width="959" height="503" alt="Task4_Batch_At5" src="https://github.com/user-attachments/assets/88e1f545-a0c8-4227-93d9-02bc38ff38df" />

### Batch Complete Indicator

<img width="729" height="284" alt="Task4_Batch_Complete" src="https://github.com/user-attachments/assets/8629c93f-b7d8-4dfd-b650-8c5cf064b182" />

### System Reset

<img width="736" height="301" alt="Task4_Batch_Reset" src="https://github.com/user-attachments/assets/7818b7b5-083b-4a34-ba47-36f56c68be90" />

## 8. 🖥️ Software Used

- CODESYS Development System V3.5
- CODESYS Control Win V3 x64
- Ladder Diagram (LD)
- CTU Counter Function Block
- TON Timer Function Block

## 9. 🔄 Expected Working

1. Press START to enable the batch processing system.
2. Release START; the system remains enabled.
3. The sensor detects objects and increments the counter.
4. When five objects are counted, the TON timer starts.
5. After three seconds, the batch-complete indicator turns ON.
6. Press RESET to clear the counter and turn OFF the system and indicator.

## 10. 🧪 Simulation Results

| Test Case | Expected Result | Status |
|---|---|---|
| Press START | System enabled | ✅ Passed |
| Release START | System remains enabled | ✅ Passed |
| Sensor detects objects | Counter increments | ✅ Passed |
| Counter reaches 5 | Timer starts | ✅ Passed |
| Timer reaches 3 seconds | BatchComplete = TRUE | ✅ Passed |
| Press RESET | Counter = 0, system OFF, indicator OFF | ✅ Passed |

## 11. 📁 Project Files

- `Task4_BatchSystem_Program.png`
- `Task4_Batch_At5.png`
- `Task4_Batch_Complete.png`
- `Task4_Batch_Reset.png`
- `Task4_Batch_System.xml`

## 12. 🏁 Conclusion

The PLC-based Batch Processing System was successfully implemented and simulated using CODESYS Ladder Logic.

The system accurately counts five objects, starts a three-second delay timer, activates the batch-complete indicator, and resets all operations when required.

---

