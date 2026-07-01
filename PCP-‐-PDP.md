# Portal PDP Calibration

## Purpose

Use this procedure to calibrate PDP shot volume and update the actual displacement values in the required locations.

## Expected

Use the **Expected** page to set up and run the calibration dispense. The calibration sequence runs both pumps through a known number of revolutions. The measured output is then used on the **Measured** page to determine the actual displacement per revolution for each pump.

1. Enter the calibration **Rate**, **Ratio**, and **Revolutions**. The Rate and Ratio should match the intended production dispense settings.

2. Confirm that the current expected pump displacement values are entered in **Displace_A** and **Displace_B**.

   - **Displace_A** is the expected displacement of Pump A in mL/rev.
   - **Displace_B** is the expected displacement of Pump B in mL/rev.
   - The expected calibration-shot volume for each pump is its displacement per revolution multiplied by the entered number of revolutions.

   Expected Material A Volume = Displace_A × Revolutions

   Expected Material B Volume = Displace_B × Revolutions

![PDP calibration expected page](https://github.com/Rwinne/Standards/blob/main/images/pcp-pdp-calibration-step-1-Updated.png)

### Expected Page Fields

| Field | Description |
|---|---|
| **Rate** | Sets the total combined material flow rate for the calibration dispense, in mL/min. This is the total of Material A and Material B together, not the rate of either individual pump. |
| **Ratio A:1** | Sets the desired Material A-to-Material B mix ratio. For example, a value of `2` represents a 2:1 ratio: two parts Material A for every one part Material B. The system uses this ratio to divide the entered total rate between Pump A and Pump B, which determines the dispense speed of each pump. |
| **Revolutions** | Sets the number of pump revolutions to run during the calibration dispense. Both Pump A and Pump B are commanded through this same number of revolutions. |
| **Displace_A** | Sets the expected displacement for Pump A, in mL per revolution. This value is used to calculate Pump A speed during the calibration dispense and to determine the expected Material A shot volume. |
| **Displace_B** | Sets the expected displacement for Pump B, in mL per revolution. This value is used to calculate Pump B speed during the calibration dispense and to determine the expected Material B shot volume. |
| **Begin Calibration** | Starts the calibration dispense. The system confirms the request, primes the pump axes, and runs both pumps for the entered number of revolutions. |

### Run the Calibration Dispense

3. Press **Begin Calibration**.

![PDP calibration confirmation message](https://github.com/Rwinne/Standards/blob/main/images/pcp-pdp-calibration-step-2.png)

4. Press **Continue** when prompted.

5. The PDP will dispense Material A and Material B using the entered Rate, Ratio, and Revolutions.

6. Collect Material A and Material B separately for measurement.

---

## Measured

Use the **Measured** page to enter the actual amount dispensed by each pump and calculate the actual displacement values.

1. Measure the collected Material A and Material B samples separately.

   Material may be measured by volume directly or by weight.

2. When material is weighed, convert the measured mass to volume using the material specific gravity.

   Volume = Mass / Specific Gravity

3. Open the **Measured** page.

![PDP calibration measured page](https://github.com/Rwinne/Standards/blob/main/images/pcp-pdp-calibration-step-2-Updated.png)

4. Enter the total measured shot volume for each material.

   Do not divide the measured volume by the number of revolutions before entering it.

### Measured Page Fields

| Field | Description |
|---|---|
| **Rate** | Displays the total calibration flow rate entered on the Expected page. This value is retained for reference during the calculation. |
| **Ratio A:1** | Displays the Material A-to-Material B ratio entered on the Expected page. This value is retained for reference during the calculation. |
| **Revolutions** | Displays the number of revolutions completed by both pumps during the calibration dispense. This value is used to calculate actual displacement. |
| **Measured_A** | Enter the total measured volume of Material A collected during the calibration dispense, in mL. Do not divide this value by the number of revolutions before entering it. |
| **Measured_B** | Enter the total measured volume of Material B collected during the calibration dispense, in mL. Do not divide this value by the number of revolutions before entering it. |
| **Calculate Calibration** | Calculates the actual displacement for Pump A and Pump B by dividing each entered measured shot volume by the calibration revolutions. |

5. Press **Calculate Calibration**.

The system calculates the actual displacement for each pump independently.

Actual Displacement A = Measured_A / Revolutions

Actual Displacement B = Measured_B / Revolutions

#### Example

If Pump A dispenses 0.102 mL during 10 revolutions:

Actual Displacement A = 0.102 / 10 = 0.0102 mL/rev

If Pump B dispenses 0.050 mL during 10 revolutions:

Actual Displacement B = 0.050 / 10 = 0.0050 mL/rev

6. Record the calculated **Actual Displacement A** and **Actual Displacement B** values from the confirmation message.

![PDP calibration result message](https://github.com/Rwinne/Standards/blob/main/images/pcp-pdp-calibration-step-4.png)

> **Note:** Pump A and Pump B are calculated independently. The measured volume from Pump A is only used for Actual Displacement A, and the measured volume from Pump B is only used for Actual Displacement B.

---

## Update Required Values

After calibration, update the calculated actual displacement values in all applicable locations.

### Manual Mode Mixed Dispense

Enter the **Actual Displacement** values in the **Manual Mode Mixed Dispense** tab for default Manual Mode settings.

![Manual Mode Mixed Dispense settings](https://github.com/Rwinne/Standards/blob/main/images/pcp-pdp-calibration-step-5-Updated.png)

### PathMaster Plugin

Enter the **Actual Displacement** values in the **PathMaster Plugin** for PathMaster dispense settings.

![PathMaster plugin settings](https://github.com/Rwinne/Standards/blob/main/images/pcp-pdp-calibration-step-6.png)

### Setup Tree

Enter the **Actual Displacement** values in the **Setup Tree** for default dispenses used in Auto Cycle.

![Setup Tree settings](https://github.com/Rwinne/Standards/blob/main/images/pcp-pdp-calibration-step-7.png)

### Front Panel

The **PDP** tab in the Front Panel displays displacement values that update live.

![Front Panel PDP settings](https://github.com/Rwinne/Standards/blob/main/images/pcp-pdp-calibration-step-8.png)

---

## Important Notes

- **Rate** is the total mixed-material flow rate.
- **Ratio A:1** determines how the total rate is divided between Pump A and Pump B.
- Both pumps run the same entered number of revolutions during the calibration dispense.
- Pump A and Pump B displacement are calculated separately from their individual measured outputs.
- The expected displacement values should be verified before running calibration.
- Enter the total measured shot volume in the **Measured_A** and **Measured_B** fields.
- The calculated actual displacement values should be updated in all applicable pump settings before returning the machine to production use.

# Taeha PCP "Actual" Pump Displacements

**Date:** 8/28/2024  
**Provided by:** John Park at Taeha

## Displacement Table (mL/rev)

| Rotor | Stator | 005 | 015 | 050 | 150 | 150A | 500 | 1000 | 1500A | 1500 | 2000A | 2000 | 5000 | 10K | 15K |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| SS | FF | 0.00560 | 0.01705 | 0.04342 | 0.17584 | 0.17584 | 0.43201 | 0.97587 | 1.51736 | 1.73190 | 2.39384 | × | 5.6 |  |  |
| SS | FE | × | 0.01485 | 0.03850 | 0.16874 | × | 0.40340 | 0.92690 | 1.36796 | × | 2.05804 | × | 6.0 |  |  |
| SS | EP | × | 0.01600 | 0.04088 | 0.17483 | × | 0.41383 | 0.90884 | × | 1.55404 | × | × | 5.7 |  |  |
| TC | FF | × | 0.01072 | 0.03958 | × | × | 0.38773 | 0.89034 | 1.47790 | × | × | × | 5.7 |  |  |
| TC | FE | × | 0.00974 | 0.03902 | 0.15368 | × | 0.34102 | 0.79098 | 1.33086 | 1.57400 | 1.93656 | × | 5.7 |  |  |
| TC | EP | × | 0.00972 | 0.03921 | 0.17731 | × | 0.36874 | 0.84802 | 1.44275 | 1.62850 | 2.23629 | 2.40650 | 6.0 |  |  |
| PP | FF | 0.00622 | 0.01731 | 0.04601 | × | × | × | × | × | × | × | × | 5.6 |  |  |
| ZC | FE | × | × | × | 0.17120 | × | × | × | × | × | × | × | × |  |  |
| ZC | EP | × | × | × | 0.17069 | × | × | × | × | × | × | × | × |  |  |

## Stator Legend

| Legend | Rubber Compound | Description | Use |
|---|---|---|---|
| FF | FFKM perfluoroelastomer | Also known as Kalrez. Used for chemical resistance to solvents. | Standard on Taeha stainless steel rotor PCP and PDP models. |
| FE | FEPM tetrafluoroethylene + propylene | Best wear resistance with good solvent compatibility. | Standard on Taeha carbide rotor PCP and PDP models. |
| EP | EPDM ethylene propylene | Good wear resistance. Solvent compatibility must be confirmed. | Alternative for Taeha carbide rotor PCP and PDP models when FEPM is not available or recommended. |

## Operating Limits

**Maximum Fluid Temperature for Taeha valves and upstream components:** 80 °C (176 °F)

The system, including heated hoses and other upstream components, may operate up to this temperature provided that no condition causes valve seals to exceed 80 °C.

> **Note:** Exceeding this limit may result in premature wear or damage to stator compounds and seals.

## Speed and Motor Encoder Information

### Stainless Steel Rotor

| Size | Maximum Rotor Speed (RPM) | Counts Per Rotor Rev |
|---|---:|---:|
| 005 | 100 | 126277 |
| 015 | 100 | 126277 |
| 050 | 100 | 126277 |
| 150 | 100 | 155520 |
| 150A | 100 | 155520 |
| 500 | 100 | 155520 |
| 1000 | 100 | 155520 |
| 1500 | 100 | 155520 |

### Tungsten Carbide Rotor

| Size | Maximum Rotor Speed (RPM) | Counts Per Rotor Rev |
|---|---:|---:|
| 005 | 10 | 126277 |
| 015 | 10 | 126277 |
| 050 | 10 | 126277 |
| 150 | 10 | 155520 |
| 150A | 10 | 155520 |
| 500 | 10 | 155520 |
| 1000 | 10 | 155520 |
| 1500 | 10 | 155520 |

## Maximum Dosing Pressure Ratings for PCP/PDP Pumps

| Model | MPa | PSI |
|---|---:|---:|
| PCP005 | 3.0 | 435 |
| PCP015 | 2.0 | 290 |
| PCP050 | 2.0 | 290 |
| PCP150 | 2.0 | 290 |
| PCP150A | 2.0 | 290 |
| PCP500 | 1.5 | 220 |
| PCP1000 | 1.8 | 260 |
| PCP1500 | 2.0 | 290 |
| PCP1500A | 2.0 | 290 |
| PCP2000 | 2.5 | 360 |
| PCP5000 | 2.0 | 290 |
| PCP10000 | 2.0 | 290 |
| PCP15000 | 2.0 | 290 |
| PCP50000 | 2.0 | 290 |

**Source:** Information provided by Enoch at Taeha on 6/25/2025.

## PCP Pressure Limits

| Item | PCP-015 | PCP-050 | PCP-150 | PCP-500 | PCP-1000 | PCP-1500 | PCP-2000 | PCP-5000 | PCP-15000 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Front Panel Gauges (psi) | 0 - 300 | 0 - 300 | 0 - 300 | 0 - 150 | 0 - 175 | 0 - 300 | 0 - 350 | 0 - 300 | 0 - 300 |
| Setup Tree Range (psi) | 0 - 289.5 | 0 - 289.5 | 0 - 289.5 | 0 - 144.5 | 0 - 174.5 | 0 - 289.5 | 0 - 349.5 | 0 - 289.5 | 0 - 289.5 |
| Critical Overpressure (psi) | 290 | 290 | 290 | 145 | 175 | 290 | 350 | 290 | 290 |
| Maximum Inlet Pressure (psi) | 85 | 85 | 85 | 85 | 85 | 85 | 85 | 85 | 85 |

## PDP Pressure Limits

| Item | PDP-015 | PDP-050 | PDP-150 | PDP-500 | PDP-1000 | PDP-1500 | PDP-2000 | PDP-5000 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Front Panel Gauges (psi) | 0 - 300 | 0 - 300 | 0 - 300 | 0 - 230 | 0 - 270 | 0 - 300 | 0 - 350 | 0 - 300 |
| Setup Tree Range (psi) | 0 - 289.5 | 0 - 289.5 | 0 - 289.5 | 0 - 219.5 | 0 - 259.5 | 0 - 289.5 | 0 - 349.5 | 0 - 289.5 |
| Critical Overpressure (psi) | 290 | 290 | 290 | 220 | 260 | 290 | 350 | 290 |
| Maximum Inlet Pressure (psi) | 85 | 85 | 85 | 85 | 85 | 85 | 85 | 85 |

## General Information

| Item | PSI | Bar | Voltage | Notes | Valid Range |
|---|---:|---:|---:|---|---|
| Transducer Ranges | 0 - 725 | 0 - 50 | 0.5 - 3 | K-Factor | 0.1 - 2 (Obsolete) |

| Item | °C | °F | Motor RPM | Carbide Motor RPM |
|---|---:|---:|---:|---:|
| Max Heat | 40 | 104 | 100 | 10 |

**Notes:**

- The **Suck Back** feature should only be present when there is no physical shutoff, typically a stopcock.
- Suckback range should be 0.1-1.0 seconds on a two-part material.
- Suckback range should be 0.1-2.0 seconds on a single-part material.

## Motor Direction

- Verify PCP/PDP motor direction during setup and testing.
- Correct rotation is **clockwise when holding the motor toward your face**.
- Several recent jobs have had pumps running backwards.
- The root cause is currently unclear and may be either Main Program or Motor Configuration related.
- Main revision **M1B** was saved on the server to address a recent occurrence.

## Common Issues

### PMX Common Issues

- Valve cannot achieve dispense speed.
- Verify maximum speed is set correctly in both locations:
  - The `.py` file for the applicable configuration and limits.
  - The motor configuration in PMX for the drive and motor maximum speed settings.