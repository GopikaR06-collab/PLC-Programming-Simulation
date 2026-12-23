# 🔢 PLC Counter Instructions – CTU (Count Up)

<p align="center">
  <img src="https://img.shields.io/badge/PLC-Programming-blue?style=for-the-badge" alt="PLC Programming"/>
  <img src="https://img.shields.io/badge/Software-CODESYS-orange?style=for-the-badge" alt="CODESYS"/>
  <img src="https://img.shields.io/badge/Language-Ladder%20Logic-green?style=for-the-badge" alt="Ladder Logic"/>
  <img src="https://img.shields.io/badge/Status-Completed-success?style=for-the-badge" alt="Completed"/>
</p>

<p align="center">
  <b>Industrial Automation | PLC Programming | Digital Object Counting</b>
</p>

---

## 📌 1. Project Overview

This project demonstrates the implementation of a **CTU (Count Up) counter** using CODESYS Ladder Diagram (LD).

The system counts objects detected by a sensor and activates an output lamp when the counter reaches a predefined preset value of 10. A reset input is provided to clear the counter and restart the counting operation.

## 🎯 2. Problem Statement

In industrial automation, counting objects accurately is essential in applications such as production lines, packaging systems and material handling.

Manual counting can lead to errors and inefficiency. This project aims to automate object counting using a PLC counter instruction and sensor-based input detection.

## 📥 3. Required Inputs

| Input | Variable | Function |
|---|---|---|
| Object Sensor | `Sensor` | Detects incoming objects |
| Reset Button | `ResetButton` | Resets the counter value to zero |

## 📤 4. Required Outputs

| Output | Variable | Function |
|---|---|---|
| Count Indicator Lamp | `CountLamp` | Turns ON when the preset count is reached |

## 🔢 5. Counter Configuration

| Parameter | Configuration |
|---|---|
| Counter Type | CTU (Count Up) |
| Counter Instance | `Counter1` |
| Preset Value (PV) | 10 |
| Count Input (CU) | `Sensor` |
| Reset Input | `ResetButton` |
| Counter Output (Q) | `CountLamp` |
| Current Value (CV) | `Counter1.CV` |

## 💻 6. Ladder Logic Program

The project implements a count-up operation using the CTU function block.

### Rung 1 – Object Counting

- Uses `Sensor` as the counter input.
- Every rising edge of the sensor signal increments the counter by one.
- The current count is monitored through `Counter1.CV`.
- The counter stops incrementing at its preset value of 10.

### Rung 2 – Counter Preset and Output

- The preset value (PV) is configured as 10.
- When the current count reaches 10, the counter output Q becomes TRUE.
- `CountLamp` turns ON to indicate that the required count has been reached.

### Rung 3 – Counter Reset

- Uses `ResetButton` as the reset input.
- When ResetButton is activated, the counter value returns to zero.
- The counter output Q becomes FALSE.
- `CountLamp` turns OFF.

## 📸 7. Project Screenshots

### 7.1 CTU Counter Program

<img width="563" height="267" alt="Task2_CTUCounter_Program" src="https://github.com/user-attachments/assets/ab5519b7-07f9-466c-b34e-a9d754157a62" />

### 7.2 Counter Reaches 10

<img width="959" height="503" alt="Task2_CTU_Count10" src="https://github.com/user-attachments/assets/25264070-29af-4505-b59f-d7dc7cade91d" />

### 7.3 Counter Reset Operation

<img width="959" height="502" alt="Task2_CTU_Reset" src="https://github.com/user-attachments/assets/15686efa-5e17-481d-a449-aede8c749f5c" />

## 🛠️ 8. Software and Tools Used

- CODESYS Development System V3.5 SP22 Patch 6
- CODESYS Control Win V3 x64
- Ladder Diagram (LD)
- CTU Function Block
- Online Monitoring and Watch Window

## ⚡ 9. Expected Working

1. Initially, the counter value is zero.
2. Activate the Sensor input to simulate object detection.
3. Each rising edge of the sensor increments the counter by one.
4. Repeat the sensor activation until the count reaches 10.
5. When the count reaches 10, CountLamp turns ON.
6. Activate ResetButton to clear the counter.
7. Counter value returns to zero and CountLamp turns OFF.

## 🧪 10. Expected Simulation Results

| Test Condition | Counter CV | CountLamp |
|---|:---:|:---:|
| Initial condition | 0 | OFF |
| First object detected | 1 | OFF |
| Five objects detected | 5 | OFF |
| Nine objects detected | 9 | OFF |
| Ten objects detected | 10 | ON |
| Reset activated | 0 | OFF |

## 📁 11. Project Files

This folder contains:

- CODESYS CTU counter program (PLCopenXML)
- Ladder Logic program screenshot
- Counter reaching preset value screenshot
- Counter reset screenshot
- Simulation and testing evidence

## 🏁 12. Conclusion

The project successfully demonstrates the operation of a PLC CTU counter using CODESYS Ladder Diagram. The system accurately increments the count based on sensor activation, activates an indicator when the preset value of 10 is reached, and resets the count when required.

This project provides practical knowledge of PLC-based counting operations used in industrial automation.

---

