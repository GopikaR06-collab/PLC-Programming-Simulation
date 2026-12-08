# PLC Basic Logic Operations Using Ladder Diagram

## 1. Project Overview
This project demonstrates three basic logic operations used in Programmable Logic Controllers (PLC) using Ladder Diagram (LD) programming.

The three operations implemented are:
- AND Logic
- OR Logic
- NOT Logic

Each program was created and tested using the PLC simulation environment.

## 2. AND Logic – Motor Control

**Objective:** The motor should turn ON only when both the START input and SAFETY input are ON.

**Input Variables:**

| Variable | Address | Description |
|---|---|---|
| START | `%IX0.0` | Start input |
| SAFETY | `%IX0.1` | Safety input |

**Output Variable:**

| Variable | Address | Description |
|---|---|---|
| MOTOR | `%QX0.0` | Motor output |

**Working:** Two normally open contacts are connected in series. The motor turns ON only when both inputs are TRUE.

## 3. OR Logic – Alarm Control

**Objective:** The alarm should turn ON when either SENSOR1 or SENSOR2 is ON.

**Input Variables:**

| Variable | Address | Description |
|---|---|---|
| SENSOR1 | `%IX0.0` | Sensor 1 input |
| SENSOR2 | `%IX0.1` | Sensor 2 input |

**Output Variable:**

| Variable | Address | Description |
|---|---|---|
| ALARM | `%QX0.0` | Alarm output |

**Working:** Two normally open contacts are connected in parallel. The alarm turns ON when at least one sensor is TRUE.

## 4. NOT Logic – Indicator Lamp

**Objective:** The indicator lamp should turn ON when the sensor input is OFF.

**Input Variable:**

| Variable | Address | Description |
|---|---|---|
| SENSOR | `%IX0.0` | Sensor input |

**Output Variable:**

| Variable | Address | Description |
|---|---|---|
| LAMP | `%QX0.0` | Indicator lamp output |

**Working:** A normally closed contact is used. The lamp turns ON when SENSOR is FALSE and turns OFF when SENSOR is TRUE.

## 5. Truth Tables

### AND Logic

| START | SAFETY | MOTOR |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

### OR Logic

| SENSOR1 | SENSOR2 | ALARM |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 1 |

### NOT Logic

| SENSOR | LAMP |
|---|---|
| 0 | 1 |
| 1 | 0 |

## 6. Software and Tools Used
- Autonomy Edge
- OpenPLC
- Ladder Diagram (LD)
- PLC Simulator

## 7. Learning Outcomes
- Understanding basic PLC logic operations.
- Implementing AND, OR and NOT logic using ladder diagrams.
- Understanding normally open and normally closed contacts.
- Testing PLC programs through simulation.

## 8. Conclusion
The three basic logic operations were implemented using Ladder Diagram programming and explored through PLC simulation. This exercise helped develop an understanding of basic PLC programming concepts and logical control operations.
