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

![PDP calibration measured page](https://github.com/Rwinne/Standards/blob/main/images/pcp-pdp-calibration-step-3.png)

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

![Manual Mode Mixed Dispense settings](https://github.com/Rwinne/Standards/blob/main/images/pcp-pdp-calibration-step-5.png)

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