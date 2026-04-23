# 5GPU Screens and Functional Notes

This page documents the 5GPU screen set, current UI observations, and the current pressure-mode requirements gathered from runoff notes and existing screen captures.

<details>
<summary><strong>Cycle Stop</strong></summary>

### Purpose
The current **Cycle Stop** screen is a legacy-style stop screen and should be updated to match the current PVA standard cycle stop format.

### Current Screen
![Cycle Stop](https://github.com/Rwinne/Standards/blob/main/images/5GPU/cycle-stop.png)

### To Do
- Update screen to match standard PVA **Cycle Stop** layout

</details>

---

<details>
<summary><strong>Jog Mode</strong></summary>

### Purpose
The **Jog Mode** screen allows the operator to manually move the ram and monitor the live process values tied to motion and pressure.

### Current Screen
![Jog Mode](https://github.com/Rwinne/Standards/blob/main/images/5GPU/jog-mode.png)

### String References
![String Library - Jog / Load-Unload](https://github.com/Rwinne/Standards/blob/main/images/5GPU/string-library-jog-load-unload.png)

The following strings appear tied to Jog and Load/Unload operation:
- `Jogging Ram Down...`
- `Jogging Ram Up...`
- `Manual Jog`
- `Load/Unload`

</details>

---

<details>
<summary><strong>Valve Toggle</strong></summary>

### Purpose
The **Valve Toggle** screen provides a manual interface for turning the valve output on or off.

### Current Screen
![Valve Toggle](https://github.com/Rwinne/Standards/blob/main/images/5GPU/valve-toggle.png)

### Displayed Information
- Valve toggle status text
- Current valve state indicator

</details>

---

<details>
<summary><strong>Load / Unload Mode</strong></summary>

### Purpose
The **Load/Unload Mode** screen allows the operator to move the ram between the configured load and unload positions.

### Current Screen
![Load / Unload Mode](https://github.com/Rwinne/Standards/blob/main/images/5GPU/load-unload-mode.png)

### Displayed Information
- Status / mode message
- Ram Position
- Pump Pressure
- Overpressure

</details>

---

<details>
<summary><strong>Ready Mode</strong></summary>

### Purpose
**Ready Mode** appears to be the primary waiting or process-ready state.

### Current Screen
![Ready Mode](https://github.com/Rwinne/Standards/blob/main/images/5GPU/ready-mode.png)

### Displayed Information
- Status / mode message
- Material Level
- Ram Position
- Pressure Timer
- Pump Pressure
- Overpressure

### Current String Library Entries
![String Library - Process Messages](https://github.com/Rwinne/Standards/blob/main/images/5GPU/string-library-process-messages.png)

The following strings appear related to process-state display logic:
- `Waiting For Start Signal...`
- `Pressurizing Material...`
- `Dispensing...`
- `Material Level Low`
- `Ram Stopped`
- `Remote Not Ready`
- `Material Loading...`

### Functional Note
**Ready Mode should begin running the ram at the initial pressure immediately**
</details>

---

<details>
<summary><strong>Material Level Alarms / Setup - Material Levels</strong></summary>

### Purpose
This screen is used to configure and monitor material level thresholds.

### Current Screen
![Material Level Alarms](https://github.com/Rwinne/Standards/blob/main/images/5GPU/material-level-alarms.png)

### Displayed Information
- Current Material Level
- Ram Position
- Empty Level Setting
- Low Level Setting
</details>

---

<details>
<summary><strong>Pressure Modes</strong></summary>

### Purpose
The **Pressure Modes** screen selects how the system transitions from Pressure 1 to Pressure 2.

### Current Screen
![Pressure Modes](https://github.com/Rwinne/Standards/blob/main/images/5GPU/pressure-modes.png)

### Available Modes
- **Single Pressure Mode**
- **Timed Pressure Mode**
- **Remote Pressure Mode**

### Displayed Information
- Mode status indicators
- Pressure Timer

</details>

---

<details>
<summary><strong>Pressure Settings</strong></summary>

### Purpose
The **Pressure Settings** screen is used to define the pressure values used during operation.

### Current Screen
![Pressure Settings](https://github.com/Rwinne/Standards/blob/main/images/5GPU/pressure-settings.png)

### Displayed Information
- Pressure 1 [1000-2000]
- Pressure 2 [1000-2000]
- Overpressure [1000-2500]
- Enabled status

### Operator Controls
- **F1** = Back
- **F3** = Home
- **ESC** = Exit / Next

</details>

---

<details>
<summary><strong>Teach Load / Unload</strong></summary>

### Purpose
This setup screen is used to teach the ram positions for load and unload.

### Current Screen
![Teach Load / Unload](https://github.com/Rwinne/Standards/blob/main/images/5GPU/teach-load-unload.png)

### Displayed Information
- Current Ram Position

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

When entering Auto Cycle, pressure should be set to this value.

### Pressure 2
**Transition Pressure**

This is the pressure value the system transitions to after the active mode condition is met.

### Single Pressure Mode
No pressure change occurs.
- Run at **Pressure 1** as soon as operator enter **Ready Mode**

### Pressure Change Timed Mode
Pressure changes from Pressure 1 to Pressure 2 after a timed delay.
- Run at **Pressure 1** as soon as operator enter **Ready Mode**
- Pressure transition occurs after a period of time set in the 5GPU recipe
- **Ram Down** output should remain on the entire time
- Requires a Cycle Start Trigger to start the timer

### Pressure Change Signal Mode
Pressure changes from Pressure 1 to Pressure 2 after a remote-machine signal is received.
- Run at **Pressure 1** as soon as operator enter **Ready Mode**
- Pressure transition occurs after the 5GPU gets a signal from the remote machine
- **Ram Down** output should remain on the entire time
</details>

---

## Notes

1. **Ready Mode** should begin running the ram at the initial pressure immediately.  

2. **Shot Timer Control Screen**
This item is being removed from requirements.

If a specific shot timer length is needed, it should be controlled through the remote machine.
</details>

---

## Suggested Immediate To-Do List

<details open>
<summary><strong>Implementation Checklist</strong></summary>

### High Priority
- Update **Cycle Stop** to standard PVA format

</details>
