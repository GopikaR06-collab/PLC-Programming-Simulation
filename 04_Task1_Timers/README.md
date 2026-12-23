# ⚙️ PLC Timer Instructions – TON, TOF & TP

<p align="center">
  <img src="https://img.shields.io/badge/PLC-Programming-blue?style=for-the-badge" alt="PLC Programming"/>
  <img src="https://img.shields.io/badge/Software-CODESYS-orange?style=for-the-badge" alt="CODESYS"/>
  <img src="https://img.shields.io/badge/Language-Ladder%20Logic-green?style=for-the-badge" alt="Ladder Logic"/>
  <img src="https://img.shields.io/badge/Status-Completed-success?style=for-the-badge" alt="Completed"/>
</p>

<p align="center">
  <b>Industrial Automation | PLC Programming | Timer-Based Control</b>
</p>

---

## 📌 1. Project Overview

This project demonstrates the implementation of three essential PLC timer instructions using **CODESYS Ladder Diagram (LD)**.

It explores time-based operations used in industrial automation to control outputs, introduce delays and generate timed pulses.

## 🎯 2. Problem Statement

In industrial automation, timers are essential for controlling operations that require specific time delays or durations.

This project aims to understand and implement different PLC timer instructions through practical programming and simulation.

## 📥 3. Required Inputs

| Input | Variable | Function |
|---|---|---|
| Start Button | `StartButton` | Activates the TON timer |
| Switch | `Switch` | Activates the TOF timer |
| Trigger | `Trigger` | Activates the TP timer |

## 📤 4. Required Outputs

| Output | Variable | Function |
|---|---|---|
| TON Lamp | `Lamp` | Indicates TON timer completion |
| TOF Lamp | `OutputLamp` | Indicates TOF timer output |
| Pulse Lamp | `PulseLamp` | Indicates TP timer pulse |

## ⏱️ 5. Timer Configuration

| Timer | Description | Preset Time |
|:---:|---|:---:|
| TON | ON-Delay Timer | 5 Seconds |
| TOF | OFF-Delay Timer | 5 Seconds |
| TP | Pulse Timer | 3 Seconds |

## 6. Ladder Logic Program

The project consists of three timer implementations.

### Rung 1 – TON (ON-Delay Timer)
- Uses StartButton as the timer input.
- Preset time is configured as 5 seconds.
- When StartButton is activated, the timer begins counting.
- After 5 seconds, Lamp turns ON.
- When the input is deactivated, the timer resets.

### Rung 2 – TOF (OFF-Delay Timer)
- Uses Switch as the timer input.
- Preset time is configured as 5 seconds.
- OutputLamp turns ON immediately when Switch is activated.
- When Switch is deactivated, the output remains ON for 5 seconds.
- After 5 seconds, OutputLamp turns OFF.

### Rung 3 – TP (Pulse Timer)
- Uses Trigger as the timer input.
- Preset time is configured as 3 seconds.
- When Trigger receives a rising edge, PulseLamp turns ON.
- The output remains ON for 3 seconds.
- After the pulse duration, PulseLamp turns OFF.

## 7. Project Screenshots

### 7.1 TON Timer Program and Simulation
<img width="959" height="497" alt="Task1_TON_Test" src="https://github.com/user-attachments/assets/e5364b9c-99c9-4b8f-a10f-558e5e68231c" />

### 7.2 TOF Timer Program and Simulation
<img width="959" height="501" alt="Task1_TOF_Test" src="https://github.com/user-attachments/assets/9d6f5f0f-6380-4899-aa56-77ec4077b7b3" />

### 7.3 TP Timer Program and Simulation
<img width="959" height="504" alt="Task1_TP_Test" src="https://github.com/user-attachments/assets/09cc1190-1a27-4088-ab10-48bbe4fea1c9" />

## 8. Software and Tools Used
- CODESYS Development System V3.5 SP22 Patch 6
- CODESYS Control Win V3 x64
- Ladder Diagram (LD)
- Online Simulation and Watch Window

## 9. Expected Working

1. Activate StartButton to begin the TON timer.
2. After 5 seconds, Lamp turns ON.
3. Activate Switch to turn ON OutputLamp.
4. Deactivate Switch; OutputLamp remains ON for 5 seconds before turning OFF.
5. Activate Trigger to generate a 3-second pulse through PulseLamp.

## 10. Expected Simulation Results

| Test Condition | Expected Result |
|---|---|
| StartButton activated | TON timer starts |
| StartButton remains ON for 5 seconds | Lamp turns ON |
| StartButton deactivated | TON resets and Lamp turns OFF |
| Switch activated | OutputLamp turns ON immediately |
| Switch deactivated | OutputLamp remains ON for 5 seconds |
| 5-second OFF delay completed | OutputLamp turns OFF |
| Trigger receives a rising edge | PulseLamp turns ON |
| 3-second pulse completed | PulseLamp turns OFF |

## 11. Project Files

This folder contains:
- CODESYS timer program files
- TON, TOF and TP ladder logic screenshots
- Timer simulation and testing evidence

## 12. Conclusion

The project successfully demonstrates three important PLC timer instructions: TON, TOF and TP. Through simulation, the operation of ON-delay, OFF-delay and pulse timing functions was studied and tested. This provides a practical understanding of time-based control in industrial automation.
