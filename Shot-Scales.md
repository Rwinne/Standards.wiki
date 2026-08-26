# Shot Scale Setup Guide

This guide provides setup information for two supported shot scale models used in our system and outlines how to use shot feedback for automatic correction of pressure or speed.

---

## Supported Models & Specifications

| Model        | Portal Range | Capacity | Readability | Preload Range (with Reduction) |
|--------------|--------------|----------|-------------|-------------------------------|
| WZB254-N     | 0–245 g      | 250 g    | 0.1 mg      | 0–50 g                        |
| WZB1403-N    | 0–1395 g     | 1400 g   | 1 mg        | 0–100 g                       |

---

# Auto Adjustment Using Shot Scale Feedback

Shot Scale feedback can be used to provide auto-adjustment in two ways:

1. Adjusting **material pressure**
2. Adjusting **dispense speed**

---

## 1. Purpose

This section defines the process the Programming Team will implement to use feedback from the Shot Scale system to adjust the amount of material being dispensed.

This process introduces the following configurable settings:

- **E-P Starting Pressure**  
  - Set in SetupTree  
  - Used as the default starting value if no known good pressure exists  
  - If prior AutoCycle calibrations exist, the last successful pressure is reused

- **SVX Starting Auger Speed**  
  - Set in SetupTree  
  - Used as the default starting value if no known good speed exists  
  - Updated after successful calibration cycles

- **Adjustment Mode**  
  - Used when dispense speed is controlling the dispense amount  
  - Determines how the system calculates the speed correction after an out-of-range shot  
  - Available options:
    - **Dynamic**
    - **Manual**

---

## 2. Adjustment Process

### 2.1 Initial Adjustment

The system uses shot scale feedback to compare the actual shot weight against the target weight.

If the shot is outside of the allowed tolerance:

- **Below target weight** → Increase the current pressure or speed
- **Above target weight** → Decrease the current pressure or speed

The amount of adjustment depends on the selected adjustment method.

---

### 2.2 Manual Adjustment

Manual adjustment is the current standard adjustment method.

A predetermined percentage from SetupTree is used to adjust the pressure or speed.

Example:

- **Adjustment Step Amount**: 5%
- **Shot Result**: Below target weight
- **Adjustment**: Increase pressure or speed by 5%

Manual adjustment uses the configured **Adjustment Step Amount** regardless of the exact percentage that the shot weight is off from the target.

---

### 2.3 Dynamic Speed Adjustment

Dynamic adjustment is available when dispense speed is controlling the dispense amount.

When using Dynamic adjustment, the system adjusts the dispense speed by the same percentage that the shot weight is off from the target.

Example:

- **Target Weight**: 10.0 g
- **Actual Weight**: 9.5 g
- **Result**: 5% low
- **Adjustment**: Increase dispense speed by 5%

Another example:

- **Target Weight**: 10.0 g
- **Actual Weight**: 10.5 g
- **Result**: 5% high
- **Adjustment**: Decrease dispense speed by 5%

This allows the system to make larger corrections when the shot is significantly off and smaller corrections as the shot gets closer to the target.

---

### 2.4 Crossover Handling

If the shot weight **crosses over** the target range from below to above, or from above to below, the system reduces the adjustment percentage by **80%**.

This prevents oscillations and improves correction accuracy as the system gets closer to the target weight.

---

### 2.5 Iteration and Stabilization

Adjustments continue until the shot weight falls within the allowed tolerance.

Upon stabilization:

- The system logs the final value as the **new baseline**
- Traceability data is stored
- The final weight and final pressure or speed settings are recorded

---

## 3. Key Features

### 3.1 User-Configurable Settings

- **Shot Weight Target** – Desired shot weight
- **Allowed Deviation** – Acceptable tolerance range
- **Starting Value** – Default if no calibration history exists
- **Adjustment Step Amount** – Percent change applied after an out-of-range result when using Manual adjustment
- **Adjustment Mode** – Determines how speed corrections are calculated when speed controls dispense amount:
  - **Dynamic** – Adjusts speed by the same percentage that the shot weight is off from target
  - **Manual** – Uses the configured Adjustment Step Amount
- **Adjustment Band** – Maximum total percentage adjustment allowed in one direction

---

### 3.2 Automatic Adjustment

The system uses shot feedback to automatically tune pressure or speed.

The value being adjusted depends on the hardware and dispense method being used:

- E/P systems adjust material pressure
- SVX systems can adjust dispense speed

---

### 3.3 Crossover Sensitivity

The system reduces the adjustment amount after a crossover event to avoid overcorrection.

A crossover occurs when the shot result moves from one side of the target range to the other.

Example:

- Shot 1 is below target
- Adjustment increases pressure or speed
- Shot 2 is above target
- The system detects a crossover and reduces the next adjustment amount by 80%

---

### 3.4 Speed Adjustment Mode

When dispense speed is used to control the dispense amount, the system includes an additional selectable field for the adjustment method.

The available options are:

- **Dynamic**
- **Manual**

#### Dynamic Adjustment

Dynamic adjustment changes the dispense speed by the same percentage that the shot weight is off from the target.

Example:

- Target Weight: 10.0 g
- Actual Weight: 9.5 g
- Result: 5% low
- Adjustment: Increase dispense speed by 5%

#### Manual Adjustment

Manual adjustment uses the current standard method.

The system adjusts the dispense speed by the configured **Adjustment Step Amount**, regardless of the exact percentage that the shot weight is off.

Example:

- Adjustment Step Amount: 5%
- If the shot is below target, increase speed by 5%
- If the shot is above target, decrease speed by 5%

---

## 4. System Behavior

1. **Entering AutoCycle or Periodic Check**
   - Use the last successful calibration value, if available
   - Otherwise, use the SetupTree default value

2. **Shot Execution**
   - Perform a test shot
   - Record the measured weight

3. **Weight Analysis**
   - Compare the measured weight to the target weight
   - Apply the allowed deviation range

4. **Adjustment**
   - Adjust pressure or speed based on the shot result
   - If using Manual adjustment, apply the configured Adjustment Step Amount
   - If using Dynamic speed adjustment, apply the same percentage that the shot weight is off from the target
   - If a crossover occurred, reduce the adjustment amount by 80%

5. **Repeat Until Stabilized**
   - Continue testing and adjusting until the shot weight is within tolerance

6. **Finalize**
   - Log the final weight and system settings
   - Save the adjusted pressure or speed as the new baseline

---

## 5. E/P Regulator Settings & Manual Mode

### 5.1 SetupTree Parameters

| Setting                         | Description                                                                |
|---------------------------------|----------------------------------------------------------------------------|
| **E/P Air Pressure SetPoint**    | Initial pressure used when starting Auto Shot Correction for the first time |
| **E/P Air Pressure Timeout**     | Time allowed for pressure to reach target                                  |
| **E/P Pressure Adjust Enabled**  | Enables or disables auto shot correction for this valve                    |
| **Pressure Adjust Step Amount**  | Percent of starting pressure to adjust when out of tolerance               |
| **Pressure Adjust Tolerance**    | ± range around target weight considered acceptable                         |
| **Pressure Adjust Band**         | Maximum total adjustment allowed in one direction                          |

---

### 5.2 Manual Mode Process

1. In the **E/P Air tab**, enter a **Setpoint** pressure value
2. In the **Shot Scale tab**, execute a shot
3. Repeat this process until a satisfactory starting pressure is found
4. Once established:
   - Enter the pressure into the **Setpoint** field
   - Click **Apply to Auto** to save it to SetupTree as the default `E/P Air Pressure SetPoint`

---

### 5.3 Auto Shot Correction Logic

When AutoCycle is run for the first time:

- It uses the `E/P Air Pressure SetPoint` as the initial reservoir pressure
- If the shot weight is out of tolerance, the system adjusts pressure by the `Pressure Adjust Step Amount`
- This repeats until:
  - A shot falls within tolerance
  - Or the pressure adjustment hits the `Pressure Adjust Band` limit
- The successful pressure is saved and reused for future AutoCycles

#### Example:

- **Initial Pressure**: 10 psi
- **Target Weight**: 2.0 g
- **Tolerance**: ±0.25 g
- **Step Amount**: 5%
- **First Shot**: 1.6 g, under target
- **Adjustment**: Increase pressure by 5% of 10 psi
- **Next Shot Pressure**: 10.5 psi

---

## 6. SVX Speed Settings & Adjustment Mode

### 6.1 SetupTree Parameters

| Setting                        | Description                                                                 |
|--------------------------------|-----------------------------------------------------------------------------|
| **SVX Starting Auger Speed**    | Initial speed used when starting Auto Shot Correction for the first time     |
| **SVX Speed Adjust Enabled**    | Enables or disables speed-based auto shot correction                         |
| **Speed Adjust Step Amount**    | Percent of starting speed to adjust when using Manual adjustment             |
| **Speed Adjust Mode**           | Selects whether speed adjustment uses Dynamic or Manual correction           |
| **Speed Adjust Tolerance**      | ± range around target weight considered acceptable                           |
| **Speed Adjust Band**           | Maximum total adjustment allowed in one direction                            |

---

### 6.2 Speed Adjust Mode

When speed is controlling the dispense amount, the system provides a selectable **Speed Adjust Mode** field.

The available options are:

- **Dynamic**
- **Manual**

---

### 6.3 Dynamic Speed Adjustment Logic

Dynamic speed adjustment calculates the correction based on how far the actual shot weight is from the target weight.

If the shot is low, the speed is increased by the same percentage that the shot was low.

If the shot is high, the speed is decreased by the same percentage that the shot was high.

#### Example:

- **Starting Speed**: 100 rpm
- **Target Weight**: 10.0 g
- **Actual Weight**: 9.5 g
- **Result**: 5% low
- **Adjustment**: Increase speed by 5%
- **Next Speed**: 105 rpm

#### Example:

- **Starting Speed**: 100 rpm
- **Target Weight**: 10.0 g
- **Actual Weight**: 10.5 g
- **Result**: 5% high
- **Adjustment**: Decrease speed by 5%
- **Next Speed**: 95 rpm

---

### 6.4 Manual Speed Adjustment Logic

Manual speed adjustment uses the configured `Speed Adjust Step Amount`.

The system does not calculate the adjustment based on the exact percentage that the shot weight is off from target.

#### Example:

- **Starting Speed**: 100 rpm
- **Target Weight**: 10.0 g
- **Actual Weight**: 9.5 g
- **Speed Adjust Step Amount**: 5%
- **Adjustment**: Increase speed by 5%
- **Next Speed**: 105 rpm

If the `Speed Adjust Step Amount` was set to 2%, the same shot result would only increase the speed by 2%.

---

## 7. E/P Module Programming Notes

### 7.1 W5796R3 Adjustment Issue

On W5796R3, the customer reported that Auto Shot Correction could increase the
pressure from approximately 16 psi to more than 30 psi during the first
adjustment.

The MAIN recovered from the customer was compared against the latest server
copy. The executable logic was identical through `#EOM`, confirming that the
issue was not caused by an incorrect MAIN version on the machine.

---

### 7.2 Diagnostic Logging

The following values were added to the MAIN log for each E/P 1 adjustment:

- Current E/P signal value
- Newly calculated E/P signal value
- Actual starting pressure
- Attempted pressure
- Actual pressure reached

The customer returned the following results:

| Adjustment | Starting Pressure | Attempted Pressure | Actual Pressure |
|------------|------------------:|-------------------:|----------------:|
| First      | 15.6 psi          | 33.7 psi           | 33.3 psi        |
| Second     | 33.3 psi          | 32.8 psi           | 32.3 psi        |

The actual pressure followed the commanded pressure within 0.4–0.5 psi. This
confirmed that the E/P regulator was responding correctly and that the
software was calculating or retaining the wrong pressure.

---

### 7.3 Root Cause

The E/P module contained generic adjustment variables that were not converted
to channel-specific variables when support for E/P 1 and E/P 2 was added.

After an adjustment error, the routine returned `ADJ1SPT` to the SetupTree
pressure but cleared only the generic variables:

```text
ADJ_SET=0
ADJ_PRV=0
ADJ_SIG=0
```

The actual E/P 1 adjustment state remained active:

```text
ADJ1SET
ADJ1PRV
ADJ1SIG
```

This allowed the next AutoCycle to start at the SetupTree pressure while the
adjustment calculation continued from a stale pressure value.

The initial E/P 1 decrease check also referenced the E/P 2 check variable.

#### Original

```text
IF(ADJ2CHK=2)
```

#### Corrected

```text
IF(ADJ1CHK=2)
```

---

### 7.4 E/P 1 Corrections

The E/P 1 calculation was updated to use the correct previous-value variable:

```text
ADJ1PRV=ADJ1SIG
```

The first adjustment now stores the SetupTree starting pressure in the correct
channel-specific variable:

```text
ADJ1PRV=(sEP1PRS*wPSI_SIG)
```

The E/P 1 error reset now clears the complete adjustment state:

```text
ADJ1SET=0
ADJ1PRV=0
ADJ1SIG=0
ADJ1SPT=sEP1PRS
tEP1PRS=sEP1PRS
ADJ1CNT=0
ADJ1CHK=0
ADJ1PER=0
ADJ1SKP=0
```

---

### 7.5 E/P 2 Corrections

The equivalent channel-specific error reset was added for E/P 2:

```text
ADJ2SET=0
ADJ2PRV=0
ADJ2SIG=0
ADJ2SPT=sEP2PRS
tEP2PRS=sEP2PRS
ADJ2CNT=0
ADJ2CHK=0
ADJ2PER=0
ADJ2SKP=0
```

Both E/P 2 adjustment outputs were corrected to use `ADJ2SIG` instead of the
generic `ADJ_SIG` variable.

The adjusted E/P 2 AutoCycle startup command was also corrected to use
`oAN2EP` instead of `oAN1EP`.

---

### 7.6 Final Result

The customer tested `W5796R3_M15.txt` and reported that it appears to have
resolved all of the E/P issues.

The unconditional E/P 1 diagnostic logging remains in the MAIN for future
troubleshooting.

---

### 7.7 Programming Takeaway

When converting a single-channel module to support multiple E/P regulators,
search the entire module for generic variables and output references. Confirm
that calculations, stored state, error resets, AutoCycle initialization, and
output commands all use the correct channel-specific variables.

When troubleshooting pressure adjustment, log both the commanded pressure and
the actual pressure. This distinguishes a calculation or state issue from an
E/P regulator, scaling, or hardware-response issue.

---

## 8. Images

![Shot Scale - Picture 1](https://github.com/Rwinne/Standards/blob/main/images/Shot%20Scale/Picture1.png?raw=true)

![Shot Scale - Picture 3](https://github.com/Rwinne/Standards/blob/main/images/Shot%20Scale/Picture3.png?raw=true)

![Shot Scale - Picture 4](https://github.com/Rwinne/Standards/blob/main/images/Shot%20Scale/Picture4.png?raw=true)

![Shot Scale - Picture 5](https://github.com/Rwinne/Standards/blob/main/images/Shot%20Scale/Picture5.png?raw=true)
