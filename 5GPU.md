# 5GPU Screens and Functional Notes

This page documents the 5GPU screen set, current UI observations, and the current pressure-mode requirements gathered from runoff notes and existing screen captures.

---

## Image Folder

All images for this page should live here:

`Standards/images/5GPU/`

---

<details>
<summary><strong>Cycle Stop</strong></summary>

### Purpose
The current **Cycle Stop** screen is a legacy-style stop screen and should be updated to match the current PVA standard cycle stop format.

### Current Screen
![Cycle Stop](images/5GPU/cycle-stop.png)

### To Do
- Update screen to match standard PVA **Cycle Stop** layout
- Verify button mapping and visuals match current company standard
- Confirm final navigation for:
  - **F1**
  - **F2**
  - **F4**
  - **ESC**

### Notes
- This screen appears visually inconsistent with the other 5GPU screens
- Standardization should be completed before final release
</details>

---

<details>
<summary><strong>Jog Mode</strong></summary>

### Purpose
The **Jog Mode** screen allows the operator to manually move the ram and monitor the live process values tied to motion and pressure.

### Current Screen
![Jog Mode](images/5GPU/jog-mode.png)

### Displayed Information
- Status / mode message
- Ram Position
- Pump Pressure
- Overpressure

### Operator Controls
- **F1** = Back
- **F2** = Jog Ram Up
- **F3** = Home
- **F4** = Jog Ram Down
- **ESC** = Exit / Next

### String References
![String Library - Jog / Load-Unload](images/5GPU/string-library-jog-load-unload.png)

The following strings appear tied to Jog and Load/Unload operation:
- `Jogging Ram Down...`
- `Jogging Ram Up...`
- `Manual Jog`
- `Load/Unload`

### To Do
- Replace `Text_To_Display` placeholder with actual status logic
- Confirm displayed message changes with ram state
- Confirm button labels match real machine behavior
- Verify consistency between Jog Mode and Load/Unload wording
</details>

---

<details>
<summary><strong>Valve Toggle</strong></summary>

### Purpose
The **Valve Toggle** screen provides a manual interface for turning the valve output on or off.

### Current Screen
![Valve Toggle](images/5GPU/valve-toggle.png)

### Displayed Information
- Valve toggle status text
- Current valve state indicator

### Operator Controls
- **F1** = Back
- **F3** = Home
- **ESC** = Exit / Next

### To Do
- Confirm whether this screen is intended for setup, service, or operator use
- Confirm whether the displayed status is command-based or readback-based
- Verify both **ON** and **OFF** graphics exist and are clear
</details>

---

<details>
<summary><strong>Load / Unload Mode</strong></summary>

### Purpose
The **Load/Unload Mode** screen allows the operator to move the ram between the configured load and unload positions.

### Current Screen
![Load / Unload Mode](images/5GPU/load-unload-mode.png)

### Displayed Information
- Status / mode message
- Ram Position
- Pump Pressure
- Overpressure

### Operator Controls
- **F2** = Load
- **F3** = Home
- **F4** = Unload

### To Do
- Replace `Text_To_Display` placeholder with actual operating text
- Confirm whether **Load** corresponds to ram down and **Unload** corresponds to ram up
- Verify pressure and ram position values update live
- Confirm wording is intuitive for operators
</details>

---

<details>
<summary><strong>Ready Mode</strong></summary>

### Purpose
**Ready Mode** appears to be the primary waiting or process-ready state and includes the most complete operator feedback.

### Current Screen
![Ready Mode](images/5GPU/ready-mode.png)

### Displayed Information
- Status / mode message
- Material Level
- Ram Position
- Pressure Timer
- Pump Pressure
- Overpressure

### Operator Controls
- **F3** = Home

### To Do
- Replace `Text_To_Display` placeholder with real status text
- Confirm when the pressure timer should be visible
- Confirm whether material level should always be displayed in Ready Mode
- Verify live update behavior for all values

### Functional Note
Per runoff notes, **Ready Mode should begin running the ram at the initial pressure immediately**
</details>

---

<details>
<summary><strong>Material Level Alarms / Setup - Material Levels</strong></summary>

### Purpose
This screen is used to configure and monitor material level thresholds.

### Current Screen
![Material Level Alarms](images/5GPU/material-level-alarms.png)

### Displayed Information
- Current Material Level
- Ram Position
- Empty Level Setting
- Low Level Setting

### Operator Controls
- **F1** = Back
- **F3** = Home
- **ESC** = Exit / Next

### Related String
From the process-message string list:
- `Material Level Low`

### To Do
- Confirm how material level percentage is calculated
- Confirm whether empty and low level values are recipe-based or machine-level settings
- Verify alarm behavior and expected operator response
</details>

---

<details>
<summary><strong>Pressure Modes</strong></summary>

### Purpose
The **Pressure Modes** screen selects how the system transitions from Pressure 1 to Pressure 2.

### Current Screen
![Pressure Modes](images/5GPU/pressure-modes.png)

### Available Modes
- **Single Pressure Mode**
- **Timed Pressure Mode**
- **Remote Pressure Mode**

### Displayed Information
- Mode status indicators
- Pressure Timer

### Operator Controls
- **F1** = Back
- **F3** = Home
- **ESC** = Exit / Next

### To Do
- Confirm only one mode can be active at a time
- Make active mode visually obvious
- Confirm whether Pressure Timer is editable here or display-only
- Confirm remote mode input mapping
</details>

---

<details>
<summary><strong>Pressure Settings</strong></summary>

### Purpose
The **Pressure Settings** screen is used to define the pressure values used during operation.

### Current Screen
![Pressure Settings](images/5GPU/pressure-settings.png)

### Displayed Information
- Pressure 1
- Pressure 2
- Overpressure
- Enabled status

### Operator Controls
- **F1** = Back
- **F3** = Home
- **ESC** = Exit / Next

### To Do
- Remove deviation setpoint from PLC screen
- Display **Pressure** and **Overpressure** values on screen
- Confirm whether values are recipe settings, PLC-provided values, or retained machine settings
- Confirm meaning of the green **Enabled** indicator
</details>

---

<details>
<summary><strong>Teach Load / Unload</strong></summary>

### Purpose
This setup screen is used to teach the ram positions for load and unload.

### Current Screen
![Teach Load / Unload](images/5GPU/teach-load-unload.png)

### Displayed Information
- Current Ram Position

### Operator Controls
- **F1** = Back
- **F2** = Jog Up
- **F3** = Home
- **F4** = Jog Down
- Teach Load
- Teach Unload

### To Do
- Confirm teach sequence
- Confirm whether values are written directly to retained settings
- Confirm any interlocks required before teaching positions
- Confirm whether jog is inching, maintained while pressed, or latched
</details>

---

<details>
<summary><strong>Process Message String References</strong></summary>

### Current String Library Entries
![String Library - Process Messages](images/5GPU/string-library-process-messages.png)

The following strings appear related to process-state display logic:
- `Waiting For Start Signal...`
- `Pressurizing Material...`
- `Dispensing...`
- `Material Level Low`
- `Ram Stopped`
- `Remote Not Ready`
- `Material Loading...`

### To Do
- Confirm where each string is called in ladder / HMI logic
- Confirm which messages appear in Ready Mode versus Jog / Load-Unload screens
- Confirm if there are any unused or legacy strings that should be removed
</details>

---

## Pressure Mode Functional Notes

<details open>
<summary><strong>Pressure Mode Requirements</strong></summary>

### Recipe Overview
The system uses three pressure operating modes:
1. **Single Pressure Mode**
2. **Pressure Change Timed Mode**
3. **Pressure Change Signal Mode**

### Pressure 1
**Starting Pressure**

When the process begins, pressure should be set to this value.

### Pressure 2
**Transition Pressure**

This is the pressure value the system transitions to after the active mode condition is met.

### Single Pressure Mode
No pressure change occurs.
- Run at **Pressure 1** for the entire cycle

### Pressure Change Timed Mode
Pressure changes from Pressure 1 to Pressure 2 after a timed delay.
- Pressure transition occurs after a period of time set in the 5GPU recipe
- **Ram Down** output should remain on the entire time
- Requires an input signal to start the timer

### Pressure Change Signal Mode
Pressure changes from Pressure 1 to Pressure 2 after a remote-machine signal is received.
- Pressure transition occurs after the 5GPU gets a signal from the remote machine
- Input signal = **Y7013**
- **Ram Down** output should remain on the entire time
</details>

---

## Runoff Notes

<details open>
<summary><strong>10/7 Runoff Notes</strong></summary>

1. **Ready Mode** should begin running the ram at the initial pressure immediately.  
   This means **Timed Mode** will require an input to start the timer.  
   If possible, the same input signal used for Remote Pressure Mode should be reused.

2. Configurable pressure values from the PLC are needed if possible.  
   Ideally the PLC should allow entry of:
   - **P1**
   - **P2**

   for timed and remote settings.
</details>

---

## Requirement Changes / Open Notes

<details open>
<summary><strong>Open Items</strong></summary>

### Display Changes
- Remove deviation setpoint from PLC screen
- Display **Pressure** and **Overpressure** values on screen

### Reference Documents
- `..\Prog\AUCO7619 D2835 Programming Notes.docx`
- Refer to the **5GPU Manual** in the **Info_from_Customer** folder

### Shot Timer Control Screen
This item is being removed from requirements.

If a specific shot timer length is needed, it should be controlled through the remote machine.
</details>

---

## Suggested Immediate To-Do List

<details open>
<summary><strong>Implementation Checklist</strong></summary>

### High Priority
- Update **Cycle Stop** to standard PVA format
- Replace all `Text_To_Display` placeholders with actual status text
- Confirm final behavior for the 3 pressure modes
- Confirm PLC ownership of Pressure 1 and Pressure 2 values
- Remove deviation setpoint from PLC-facing screen(s)

### Medium Priority
- Confirm material level calculation and alarm thresholds
- Confirm whether Ready Mode always shows timer, level, and pressure data
- Confirm Load/Unload and Jog wording against actual ram direction
- Confirm valve toggle access level and behavior

### Validation
- Verify all button mappings against actual ladder / HMI navigation
- Verify all displayed values are live and not placeholders
- Verify only one pressure mode can be active at runtime
</details>
