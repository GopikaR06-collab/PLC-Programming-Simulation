# ⚙️ PLC Programming and Simulation

<p align="center">
  <img src="https://img.shields.io/badge/PLC-Programming-blue?style=for-the-badge" alt="PLC Programming" />
  <img src="https://img.shields.io/badge/Software-CODESYS-orange?style=for-the-badge" alt="CODESYS" />
  <img src="https://img.shields.io/badge/Language-Ladder%20Logic-purple?style=for-the-badge" alt="Ladder Logic" />
  <img src="https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge" alt="Completed" />
</p>

<p align="center">
  A collection of PLC programming exercises and industrial automation simulations using Ladder Diagram (LD).
</p>

---

## 📌 Project Overview

This repository contains practical PLC programming exercises and industrial automation simulations developed using **CODESYS and Ladder Diagram (LD) programming**.

The project focuses on understanding PLC fundamentals, logic operations, motor control, timers, counters, edge detection, and sensor-based automation through simulation.

## 📂 Projects Included

### 🔹 Week 1 – PLC Fundamentals

#### 1. Motor START/STOP Control
[View Project](https://github.com/GopikaR06-collab/PLC-Programming-Simulation/tree/main/01_Motor_Start_Stop_Control)

- Implemented motor START and STOP control using Ladder Logic.
- Used a self-holding (latching) circuit.
- Practiced normally open and normally closed contacts.

#### 2. Basic Logic Operations
[View Project](https://github.com/GopikaR06-collab/PLC-Programming-Simulation/tree/main/02_Basic_Logic_Operations)

Implemented three fundamental PLC logic operations:

- **AND Logic:** Motor control using two series inputs.
- **OR Logic:** Alarm control using parallel inputs.
- **NOT Logic:** Indicator lamp control using a normally closed contact.

#### 3. Mini Project – Object Detection Conveyor System
[View Project](https://github.com/GopikaR06-collab/PLC-Programming-Simulation/tree/main/03_Mini_Project)

- Designed a simulated object detection conveyor system.
- Used a START/STOP control circuit and object sensor.
- Controlled conveyor motor and warning lamp based on object detection.

---

### 🔹 Week 2 – Timers, Counters & Intermediate Ladder Logic

#### 4. PLC Timer Instructions – TON, TOF & TP
[View Project](https://github.com/GopikaR06-collab/PLC-Programming-Simulation/tree/main/04_Task1_Timers)

- Implemented TON (On-Delay Timer).
- Implemented TOF (Off-Delay Timer).
- Implemented TP (Pulse Timer).
- Tested timer operations through simulation.

#### 5. PLC Counter Instructions – CTU
[View Project](https://github.com/GopikaR06-collab/PLC-Programming-Simulation/tree/main/05_Task2_Counter)

- Implemented a CTU (Count Up) counter.
- Counted sensor activations.
- Activated an indicator when the count reached 10.
- Implemented counter reset functionality.

#### 6. Edge Detection – R_TRIG
[View Project](https://github.com/GopikaR06-collab/PLC-Programming-Simulation/tree/main/06_Task3_Edge_Detection)

- Implemented rising edge detection using R_TRIG.
- Counted individual push-button presses.
- Prevented repeated counting while holding the button.
- Implemented counter reset functionality.

#### 7. Combined Batch Processing System
[View Project](https://github.com/GopikaR06-collab/PLC-Programming-Simulation/tree/main/07_Task4_Batch_System)

- Developed a batch processing system using Ladder Logic.
- Counted objects using a CTU counter.
- Started a TON timer when the count reached five.
- Activated a batch-complete indicator after three seconds.
- Implemented START and RESET controls.

#### 8. Mini Project – Automatic Bottle Counting System
[View Project](https://github.com/GopikaR06-collab/PLC-Programming-Simulation/tree/main/08_Task5_Bottle_Counting_System)

- Developed an automatic bottle counting system.
- Controlled a conveyor motor using START and STOP buttons.
- Detected bottles using a sensor input.
- Activated a full indicator when 10 bottles were counted.
- Implemented counter reset functionality.

---

## 🛠️ Tools and Technologies

- **CODESYS Development System V3.5**
- **CODESYS Control Win V3 x64**
- Ladder Diagram (LD)
- PLC Function Blocks
- PLC Simulation

## 🎯 Learning Outcomes

- Understanding PLC programming fundamentals.
- Developing and testing Ladder Diagram programs.
- Implementing AND, OR and NOT logic operations.
- Understanding motor control and latching circuits.
- Working with TON, TOF and TP timer instructions.
- Implementing CTU counters and R_TRIG edge detection.
- Developing sensor-based automation systems.
- Combining timers, counters and control logic.
- Testing and debugging PLC programs through simulation.

## 🏁 Conclusion

This repository documents my practical learning and implementation of PLC programming concepts through simulation-based exercises and automation projects.

By completing these tasks, I gained hands-on experience with Ladder Logic, timer and counter instructions, edge detection, motor control, and sensor-based automation using CODESYS.

---

<p align="center">
  <strong>PLC PROGRAMMING | INDUSTRIAL AUTOMATION | LADDER LOGIC</strong>
  <br>
  <em>Learning through practical implementation and simulation.</em>
</p>

