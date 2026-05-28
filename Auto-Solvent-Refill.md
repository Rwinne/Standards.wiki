# Auto Solvent Refill
**Revision: D**

## Revision History

| REV LEVEL | REV DESCRIPTION                                             | DATE        | INITIALS |
|-----------|-------------------------------------------------------------|-------------|----------|
| A         | ORIGINAL RELEASE                                            | 2/6/2024    | JMM      |
| B         | UPDATED INFO, ADDING CLARITY TO SYSTEM FUNCTIONALITY        | 12/10/2024  | JMM      |
| C         | UPDATED BOTTLE SENSOR PHOTO, CHANGED BOTTLE SENSOR TO H/L   | 4/17/2025   | JMM      |
| D         | UPDATED SOLVENT/PURGE ASSEMBLY LABELING TO USE STATION-BASED CUP DESIGNATIONS INSTEAD OF HEAD-BASED DESIGNATIONS | 5/28/2026 | RWW      |

---

## Sensor Logic & Specifications

### Bottle Sensor (PNP NO/NC)  
[IFM KI6000 Datasheet](https://www.ifm.com/us/en/product/KI6000)

- **HIGH**: `EMPTY`  
- **LOW**: `'FULL'` → **ERROR**

### Sensor Dial Configuration

- **Dial 1 (Top):** Sensitivity  
- **Dial 2 (Bottom):** NO/NC → Should be set to **NC**

![Solvent Refill](https://github.com/Rwinne/Standards/blob/main/images/SolventRefill1.JPG)
![Solvent Refill](https://github.com/Rwinne/Standards/blob/main/images/SolventRefill2.JPG)

---

### Cup Sensor (PNP NO)  
[IFM KF5001 Datasheet](https://www.ifm.com/us/en/product/KF5001)

- **OFF**: `EMPTY`  
- **ON**: `'OVERFLOW'` → **ERROR**

### Cup Sensor Configuration

- **Dial:** Sensitivity  

![Solvent Refill](https://github.com/Rwinne/Standards/blob/main/images/SolventRefill3.JPG)
![Solvent Refill](https://github.com/Rwinne/Standards/blob/main/images/SolventRefill4.JPG)

---

## Manual Mode

- Toggle button for electronic solenoid control
- Allows manual solvent fill through the selected solvent refill station

---

## Auto Mode

- Adjustable time field from **0.1s – 15s** to run a timed solvent flush
- Set default value to **1s**, if applicable
- Perform timed fill after valves purge
- Add delay to both sensor triggers
  - Example: if sensor is tripped for more than **1 second**, trigger an error

---

## Error Checking

### Bottle Sensor

- Check status before purge cycle is run
- Check status before dispense program is run
- If sensor is tripped, **STOP** and trigger **ERROR**

### Cup Overflow Sensor

- Check status before purge cycle is run
- Check status before dispense program is run
- If sensor is tripped, **STOP** and trigger **ERROR**

---

## Actions Upon Error

### Bottle Full Error

**Message:**  
`Solvent reservoir full. Remove drain bottle and empty.`

- Ensure electronic solenoid is turned **OFF** to prevent flow
- Once bottle is emptied by user:
  - Retest sensor by clicking **OK**
  - If sensor is no longer tripped, return to normal machine functionality

---

### Cup Sensor Error

**Message:**  
`Suspected overflow/obstruction in drain line detected. Check and clean purge cups as required.`

- Ensure electronic solenoid is turned **OFF** to prevent flow
- Once cups are cleaned or checked:
  - Retest sensor by clicking **OK**
  - If sensor is no longer tripped, return to normal machine functionality

---

## Solvent/Purge Assembly Labeling

Solvent/Purge assemblies should use station-based labeling instead of head-based labeling.

The head designation on the cable and fluid line labels is no longer required for this assembly. In some cases, the previous head-based labels could refer to a head position that could not physically reach the cup location. To simplify the assembly and avoid incorrect labeling, each solvent cup and drain should now be identified by station number.

Stations should increment from **left to right, front to back**.

### Correct Label Format

Labels should read:

- `Solvent Cup 1`
- `Solvent Drain 1`
- `Solvent Cup 2`
- `Solvent Drain 2`

Continue numbering as needed based on the number of solvent cups on the system.

### Previous Label Format

Do not use head-based labels such as:

- `HD1 Solvent Cup`
- `HD1 Solvent Drain`

### Programming / HMI Messaging

Programmers should make machine messaging match the new station-based labeling.

Use messages that reference the solvent cup or drain station number rather than a head designation.

Example:

**Preferred:**

> Check Solvent Cup 1 for overflow or obstruction.

**Avoid:**

> Check HD1 Solvent Cup for overflow or obstruction.

---

## Recommended Station-Based Error Message Examples

Use station-based messaging when the system can identify the affected cup or drain.

### Cup Overflow / Obstruction

`Suspected overflow or obstruction detected at Solvent Cup 1. Check and clean Solvent Cup 1 and Solvent Drain 1 as required.`

### Drain Bottle Full

`Solvent reservoir full. Remove drain bottle and empty.`

### Manual Fill / Purge Prompt

`Running solvent refill for Solvent Cup 1.`

### Operator Check Prompt

`Check Solvent Cup 1 and Solvent Drain 1 before continuing.`