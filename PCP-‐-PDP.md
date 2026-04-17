# Portal PCP/PDP Calibration

## Purpose
Use this procedure to calibrate PCP/PDP shot volume and update the actual displacement values in the required locations.

## Procedure

1. Enter the expected volume of the shot based on **Rate**, **Ratio**, and **Revolutions** in the **Displace A** and **Displace B** windows.

![Calibration entry screen](https://github.com/Rwinne/Standards/blob/main/images/pcp-pdp-calibration-step-1.png)

2. Press **Begin Calibration**. The message screen below will pop up.

![Calibration entry screen](https://github.com/Rwinne/Standards/blob/main/images/pcp-pdp-calibration-step-2.png)

3. Press **Continue** and the PCP/PDP will dispense.

4. Weigh the shots and convert the mass to volume.

   **Formula:** `Volume = Mass / Specific Gravity`

5. Enter the actual shot volume in the **Measured A** and **Measured B** windows.

![Calibration entry screen](https://github.com/Rwinne/Standards/blob/main/images/pcp-pdp-calibration-step-3.png)

6. Press **Calculate Calibration**. The message below will pop up.

7. Record the **Actual Displacement**.

![Calibration entry screen](https://github.com/Rwinne/Standards/blob/main/images/pcp-pdp-calibration-step-4.png)

## Update Required Values

### Manual Mode Mixed Dispense
Enter the **Actual Displacement** values in the **Manual Mode Mixed Dispense** tab for default Manual Mode settings.

![Calibration entry screen](https://github.com/Rwinne/Standards/blob/main/images/pcp-pdp-calibration-step-5.png)

### PathMaster Plugin
Enter the **Actual Displacement** values in the **PathMaster Plugin** for path dispense settings.

![Calibration entry screen](https://github.com/Rwinne/Standards/blob/main/images/pcp-pdp-calibration-step-6.png)

### Setup Tree
Enter the **Actual Displacement** values in **Setup Tree** for default dispenses in Auto Cycle.

![Calibration entry screen](https://github.com/Rwinne/Standards/blob/main/images/pcp-pdp-calibration-step-7.png)

### Front Panel
The **PCP/PDP** tab in **Front Panel** has been updated to include displacement values that update live.

![Calibration entry screen](https://github.com/Rwinne/Standards/blob/main/images/pcp-pdp-calibration-step-8.png)



# Taeha PCP "Actual" Pump Displacements  
**Date:** 8/28/2024  
**Provided by:** John Park at Taeha

---

## Displacement Table (ml/rev)

| ROTOR            | STATOR | 005     | 015     | 050     | 150     | 150A    | 500     | 1000    | 1500A   | 1500    | 2000A   | 2000    | 5000 | 10K | 15K |
|------------------|--------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|------|-----|-----|
| SS               | FF     | 0.00560 | 0.01705 | 0.04342 | 0.17584 | 0.17584 | 0.43201 | 0.97587 | 1.51736 | 1.73190 | 2.39384 | ×       | 5.6  |     |     |
|                  | FE     | ×       | 0.01485 | 0.03850 | 0.16874 | ×       | 0.40340 | 0.92690 | 1.36796 | ×       | 2.05804 | ×       | 6.0  |     |     |
|                  | EP     | ×       | 0.01600 | 0.04088 | 0.17483 | ×       | 0.41383 | 0.90884 | ×       | 1.55404 | ×       | ×       | 5.7  |     |     |
| TC               | FF     | ×       | 0.01072 | 0.03958 | ×       | ×       | 0.38773 | 0.89034 | 1.47790 | ×       | ×       | ×       | 5.7  |     |     |
|                  | FE     | ×       | 0.00974 | 0.03902 | 0.15368 | ×       | 0.34102 | 0.79098 | 1.33086 | 1.57400 | 1.93656 | ×       | 5.7  |     |     |
|                  | EP     | ×       | 0.00972 | 0.03921 | 0.17731 | ×       | 0.36874 | 0.84802 | 1.44275 | 1.62850 | 2.23629 | 2.40650 | 6.0  |     |     |
| PP               | FF     | 0.00622 | 0.01731 | 0.04601 | ×       | ×       | ×       | ×       | ×       | ×       | ×       | ×       | 5.6  |     |     |
| ZC               | FE     | ×       | ×       | ×       | 0.17120 | ×       | ×       | ×       | ×       | ×       | ×       | ×       | ×    |     |     |
|                  | EP     | ×       | ×       | ×       | 0.17069 | ×       | ×       | ×       | ×       | ×       | ×       | ×       | ×    |     |     |
---

## Stator Legend

Legend | Rubber Compound                   | Description                                                              | Use
-------|-----------------------------------|-------------------------------------------------------------------------|--------------------------------------------------------------------------------------------
FF     | FFKM perfluoroelastomer           | aka "Kalrez" – use for chemical resistance to solvents                 | Standard on Taeha stainless steel rotor PCP & PDP models
FE     | FEPM tetrafluoroethylene + propylene | Best wear resistance, good solvent compatibility                    | Standard on Taeha carbide rotor PCP & PDP models
EP     | EPDM ethylene propylene           | Good wear resistance, must check for solvent compatibility             | Alternative for Taeha carbide rotor PCP & PDP when FEPM is not available or recommended

---

## Operating Limits

**Maximum Fluid Temperature (Taeha Valves and Upstream Components):** 80 °C (176 °F)  

The system — including heated hoses and other upstream components — may operate up to this temperature, provided that **no conditions cause the valve seals to exceed 80 °C**.  

> ⚠️ **Note:** Exceeding this limit may result in premature wear or damage to stator compounds and seals.

---

## Speed and Motor Encoder Info

### Stainless Steel (SS) Rotor

Size  | Max Rotor Speed (RPM) | Counts Per Rotor Rev
------|------------------------|-----------------------
005   | 100                    | 126277
015   | 100                    | 126277
050   | 100                    | 126277
150   | 100                    | 155520
150A  | 100                    | 155520
500   | 100                    | 155520
1000  | 100                    | 155520
1500  | 100                    | 155520

### Tungsten Carbide (TC) Rotor

Size  | Max Rotor Speed (RPM) | Counts Per Rotor Rev
------|------------------------|-----------------------
005   | 10                     | 126277
015   | 10                     | 126277
050   | 10                     | 126277
150   | 10                     | 155520
150A  | 10                     | 155520
500   | 10                     | 155520
1000  | 10                     | 155520
1500  | 10                     | 155520


## Max Dosing Pressure Ratings for PCP/PDP Pumps

| Model     | MPa | PSI |
|----------|----:|----:|
| PCP005   | 3.0 | 435 |
| PCP015   | 2.0 | 290 |
| PCP050   | 2.0 | 290 |
| PCP150   | 2.0 | 290 |
| PCP150A  | 2.0 | 290 |
| PCP500   | 1.5 | 220 |
| PCP1000  | 1.8 | 260 |
| PCP1500  | 2.0 | 290 |
| PCP1500A | 2.0 | 290 |
| PCP2000  | 2.5 | 360 |
| PCP5000  | 2.0 | 290 |
| PCP10000 | 2.0 | 290 |
| PCP15000 | 2.0 | 290 |
| PCP50000 | 2.0 | 290 |

**Source:** Information provided by Enoch @ Taeha on 6/25/2025

## PCP

|                          | PCP-015    | PCP-050    | PCP-150    | PCP-500    | PCP-1000   | PCP-1500   | PCP-2000   | PCP-5000   | PCP-15000  |
|--------------------------|------------|------------|------------|------------|------------|------------|------------|------------|------------|
| Front panel gauges (psi) | 0 - 300    | 0 - 300    | 0 - 300    | 0 - 150    | 0 - 175    | 0 - 300    | 0 - 350    | 0 - 300    | 0 - 300    |
| Setup tree range (psi)   | 0 - 289.5  | 0 - 289.5  | 0 - 289.5  | 0 - 144.5  | 0 - 174.5  | 0 - 289.5  | 0 - 349.5  | 0 - 289.5  | 0 - 289.5  |
| Critical over pressure   | 290        | 290        | 290        | 145        | 175        | 290        | 350        | 290        | 290        |
| Max inlet pressure (psi) | 85         | 85         | 85         | 85         | 85         | 85         | 85         | 85         | 85         |

## PDP

|                          | PDP-015    | PDP-050    | PDP-150    | PDP-500    | PDP-1000   | PDP-1500   | PDP-2000   | PDP-5000   |
|--------------------------|------------|------------|------------|------------|------------|------------|------------|------------|
| Front panel gauges (psi) | 0 - 300    | 0 - 300    | 0 - 300    | 0 - 230    | 0 - 270    | 0 - 300    | 0 - 350    | 0 - 300    |
| Setup tree range (psi)   | 0 - 289.5  | 0 - 289.5  | 0 - 289.5  | 0 - 219.5  | 0 - 259.5  | 0 - 289.5  | 0 - 349.5  | 0 - 289.5  |
| Critical over pressure   | 290        | 290        | 290        | 220        | 260        | 290        | 350        | 290        |
| Max inlet pressure (psi) | 85         | 85         | 85         | 85         | 85         | 85         | 85         | 85         |

## General Information

| Item              | psi     | bar    | voltage    | Notes                 | Valid Range          |
|-------------------|---------|--------|------------|-----------------------|----------------------|
| Transducer Ranges | 0 - 725 | 0 - 50 | 0.5 - 3    | K-Factor              | 0.1 - 2 (Obsolete)   |

| Item     | Deg C | Deg F | Motor RPM | Carbide Motor RPM |
|----------|------:|------:|----------:|------------------:|
| Max Heat | 40    | 104   | 100       | 10                |

**Notes:**
- **Suck Back feature should only be present when there is no physical shutoff (typically a stopcock).**
- **Suckback Range should be 0.1–1 sec on a 2-part material and 0.1–2 sec on a single-part.**

### Motor Direction

- Verify PCP/PDP motor direction during setup and testing.
- Correct rotation is **clockwise when holding the motor toward your face**.
- Several recent jobs have had pumps running backwards.
- Root cause is currently unclear and may be either **Main Program** or **Motor Configuration** related.
- Main revision **M1B** was saved on the server to address a recent occurrence.


## Common Issues

### PMX Common Issues
- **Valve can’t achieve dispense speed.**
- **Make sure max speed is set correctly in both places:**
  - The **`.py` file** (your configuration / limits)
  - The **motor configuration in PMX** (drive/motor max speed settings)
