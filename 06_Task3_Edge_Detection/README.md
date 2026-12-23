# ⚡PLC Edge Detection – R_TRIG (Rising Edge)

<p align="center">
  <img src="https://img.shields.io/badge/PLC-Programming-blue" alt="PLC Programming" />
  <img src="https://img.shields.io/badge/CODESYS-Ladder%20Logic-orange" alt="CODESYS Ladder Logic" />
  <img src="https://img.shields.io/badge/Edge%20Detection-R_TRIG-purple" alt="Edge Detection R_TRIG" />
  <img src="https://img.shields.io/badge/Status-Completed-brightgreen" alt="Completed" />
</p>

---

## 1. 📌 Project Overview

This task demonstrates the use of the **R_TRIG (Rising Edge Trigger)** function block in PLC programming.

The system detects the transition of a push button from FALSE to TRUE and generates a single-cycle pulse. This pulse is used to increment a counter exactly once for each button press.

## 2. 🎯 Objective

- Understand rising edge detection in PLC programming.
- Implement the R_TRIG function block.
- Increment a counter once for each button press.
- Prevent repeated counting while the button is held.
- Reset the counter using a reset button.

## 3. ⚙️ Input Variables

| Variable      | Description        |
| ------------- | ------------------ |
| `PushButton`  | Input push button  |
| `ResetButton` | Resets the counter |

## 4. 💡 Output / Internal Variables

| Variable      | Description                                  |
| ------------- | -------------------------------------------- |
| `EdgeCount`   | Stores the number of detected button presses |
| `RisingEdge1` | R_TRIG function block instance               |
| `EdgeCounter` | CTU counter instance                         |

## 5. 🔧 Function Block Configuration

**R_TRIG – Rising Edge Detection**

| Parameter | Connection      |
| --------- | --------------- |
| CLK       | `PushButton`    |
| Q         | `RisingEdge1.Q` |

**CTU – Count Up Counter**

| Parameter | Connection      |
| --------- | --------------- |
| CU        | `RisingEdge1.Q` |
| RESET     | `ResetButton`   |
| PV        | `100`           |
| CV        | `EdgeCount`     |

## 6. 🪜 Ladder Logic Explanation

**Rung 1 – Rising Edge Detection**

The R_TRIG function block monitors the push button. It generates a one-cycle TRUE pulse whenever the input changes from FALSE to TRUE.

**Rung 2 – Counter Operation**

The CTU counter receives the rising-edge pulse and increments the count by one for every detected button press.

**Rung 3 – Counter Reset**

When the reset button is activated, the counter value is cleared to zero.

## 7. 📸 Project Screenshots

### Counter Incremented to 2
<img width="959" height="500" alt="Task3_Edge_Count2" src="https://github.com/user-attachments/assets/1b160d6e-e271-4c9f-af87-81ebf0f04e9e" />

### Counter Reset
<img width="959" height="503" alt="Task3_Edge_Reset" src="https://github.com/user-attachments/assets/126739d8-d411-4b15-873d-9862c5dddf4f" />

## 8. 🖥️ Software Used

- CODESYS Development System V3.5
- CODESYS Control Win V3 x64
- Ladder Diagram (LD)
- R_TRIG and CTU function blocks

## 9. 🔄 Expected Working

1. Initially, the counter value is zero.
2. When the push button is pressed, the counter increments by one.
3. Holding the push button does not increase the count repeatedly.
4. Releasing and pressing the button again increments the count once more.
5. Activating the reset button clears the counter value to zero.

## 10. 🧪 Simulation Results

| Test Case                | Expected Result | Status   |
| ------------------------ | --------------- | -------- |
| Initial counter value    | 0               | ✅ Passed |
| First button press       | Count = 1       | ✅ Passed |
| Button held continuously | Count remains 1 | ✅ Passed |
| Second button press      | Count = 2       | ✅ Passed |
| Reset activated          | Count = 0       | ✅ Passed |

## 11. 📁 Project Files

- `Task3_Edge_Count2.png`
- `Task3_Edge_Reset.png`
- `Task3_Edge_Detection.xml`

## 12. 🏁 Conclusion

The rising edge detection task was successfully implemented and simulated using the R_TRIG and CTU function blocks in CODESYS.

The system accurately detects individual push-button presses, prevents repeated counting while the button is held, and resets the counter when required.

---

