# Cartridge Drive Function Overview

## Purpose
This document explains the full cartridge-drive behavior for the PVAPortal E2O system. It is intended for engineering, controls, service, and documentation use.

The cartridge-drive behavior can be thought of as five related functions:

1. manual cartridge functions
2. unload / retract
3. load / re-engagement
4. preload pressure build
5. dispense start / stop behavior

---

## System intent
The cartridge-drive logic is designed to do two separate jobs safely:

- give the operator a controlled way to replace or service the cartridge
- re-engage the ram and material pressure in a controlled, feedback-based way

This is important because the code does **not** simply move the ram forward and backward blindly. Instead, it uses:

- state checks
- home / retract status
- pressure feedback
- torque limits
- different motion stages

That makes the cartridge-drive behavior safer and more repeatable.

---

## High-level behavior
The intended full cartridge-handling flow is:

1. **Unload / Retract** the ram
2. **Operator replaces or reloads** the cartridge
3. **Load** the cartridge by re-engaging the ram
4. **Build preload pressure** if enabled
5. **Start dispensing**
6. **Stop dispensing**, then retract/back off as required

---

## New 6 oz and 12 oz Design Update

The updated cartridge-drive design supports both 6 oz and 12 oz cartridges. The
following hardware and controls changes were reviewed with Product Development.

### New position sensors

- **Cylinder In-Place Sensor**: confirms that the cylinder is physically in
  place. It does not independently confirm that the cartridge is loaded or
  correctly seated.
- **Handle Down Sensor**: confirms that the retaining handle is in the run
  position.
- **Home Sensor**: remains in use and confirms that the cartridge-drive ram is
  fully retracted or home.

The Cylinder In-Place and Handle Down sensors will both be required in software
before cartridge loading or production operation is allowed. These are standard
controls interlocks only. Hardware safety requirements must be defined by
Engineering and Electrical.

### Removed sensors

The updated design removes the following sensors:

- Forward Limit
- Backward Limit
- Full
- Empty

The Home Sensor remains in use.

### Mechanical drive conversion

The gearbox was removed and the belt ratio was changed. Product Development
provided the following conversion for the updated drive system:

- **2,200 motor counts per linear millimeter of plunger travel**

The plungers are unchanged, so the existing relationship between linear plunger
travel and material displacement remains applicable. The new counts-per-
millimeter value must be used to calculate the commanded linear travel.

`Plunger Travel (mm) = Motor Counts / 2,200`

`Motor Counts = Plunger Travel (mm) × 2,200`

### Material-path change and validation status

The updated design includes a 90-degree fitting in the material path, replacing
the previous straight path. This change may affect material flow, pressure,
dispense response, and the relationship between drive RPM and delivered flow.

At the time of the design review:

- no dispense testing had been completed with the new design
- a pressure test had been performed using water
- no material had been dispensed through the updated system

Programming can implement the defined motion, position conversion, and controls
interlocks, but cannot validate material performance at the valve. Product
Development is responsible for completing dispense testing and confirming that
the updated hardware provides acceptable flow, pressure, and dispense
performance. Documented baseline performance data should be established before
the design is sold or installed on production equipment.

### Open safety concerns

The following safety concerns were raised during the design review:

- The new design does not currently include a defined hardware safety interlock
  or control-safety function for the new conditions.
- The new design introduces a new pinch point that requires mechanical and
  safety review.

Product Development and the appropriate Engineering, Electrical, and Safety
stakeholders must define the required hardware safety behavior. Programming can
implement the defined software behavior after the requirements have been
formally established.

---

## Manual cartridge functions
In manual mode, the cartridge-drive system supports these selectable functions:

- preload pressure
- pressure release
- load
- unload

### Practical meaning
This gives the operator or technician individual control over the cartridge-drive behaviors without needing to run the full production cycle.

---

## Core state rule before load or dispense
A key rule in the cartridge-drive logic is that the system wants the cartridge drive to already be in the correct retracted state before certain actions are allowed.

If `POS_VALC = 0`, the code blocks the action and displays:

> Cartridge Drive Needs to be Retracted

### Practical meaning
The expected sequence is:

- first run **Unload / Retract**
- then run **Load**
- then allow normal production behavior

This prevents the ram from trying to engage or dispense while still in the wrong mechanical state.

---

# 1. Unload / Retract Behavior

## Purpose
The unload / retract routine pulls the ram back to its retracted or home condition so the cartridge can be safely serviced or replaced.

## What the unload routine does
The unload routine:

- checks whether the ram is already home
- sets the motion direction to reverse
- disables certain manual motion behavior
- temporarily adjusts motion limits as needed
- enables the drive
- jogs the ram in the unload direction
- continues until the home condition is met
- stops motion and marks the cartridge as retracted

## Key result
When retract is complete, the routine sets:

- `POS_VALC = 1`

and displays a message equivalent to:

> Cartridge Retracted

### Practical meaning
This flag is what allows the next load sequence to proceed.

---

## Retract behavior when dispensing turns off
When the cartridge-drive dispense routine turns off, the code automatically starts retract behavior and closes the cartridge valve output.

### Practical meaning
Stopping the cartridge drive does not simply stop motion. It also initiates a controlled back-off / retract action so the system is left in a safer state for the next cycle.

---

## Retract modes
The retract logic supports multiple styles of retract behavior.

### Retract mode options
- **Disabled retract**: stop without an active retract move
- **Timed retract**: retract for a programmed duration
- **Pressure-based retract**: retract until pressure falls to the programmed target

### Practical meaning
This allows the machine to be tuned depending on the material and process requirements.

For example:

- some materials may only need a short timed back-off
- other materials may benefit from retracting until pressure drops to a specific target

---

# 2. Load Behavior

## Purpose
The load routine is used after retract and cartridge replacement. It re-engages the ram with the cartridge in a controlled way.

This is not just a forward jog. It is a multi-step operator-assisted sequence.

---

## Step 1: Verify retracted state
The load routine first checks `POS_VALC`.

- If the cartridge drive is not retracted, load is blocked.
- If the cartridge drive is retracted, the routine continues.

### Intent
This prevents the machine from trying to load a new cartridge while the ram is still forward.

---

## Step 2: Save page and disable manual motion
The code stores the current page in `tPAGE`, turns off trackball control, and closes access-related logic before automatic motion begins.

### Intent
This prepares the machine for a controlled automatic move and prevents unwanted manual motion during the load sequence.

---

## Step 3: Move to cartridge service position
The machine compares its current position to `PT_CRT`.

If it is not already near that point, it:

- performs a safe Z move
- raises axes as needed
- moves to `PT_CRT`

`PT_CRT` is the **cartridge replacement or cartridge access position**.

---

## Step 4: Pause for operator cartridge replacement
At the cartridge position, the sequence pauses and prompts the operator to perform the physical cartridge replacement step.

Typical operator actions are:

- enable light curtain bypass if required
- replace the cartridge
- press Continue

The sequence uses `DRFLAG = 0` during this operator-access stage.

### Intent
This creates a controlled handoff between automatic motion and operator intervention.

---

## Step 5: Verify clamp condition
Before proceeding, the code checks the clamp input.

- If the clamp condition is wrong, the routine branches to a warning.
- If the clamp condition is acceptable, the routine continues.

### Intent
This makes sure the machine is in a valid access or load-ready condition before re-engaging the ram.

---

## Step 6: Move to controlled engagement position
After operator confirmation, the routine restores gantry power and motion state, performs a safe move, and then moves to `PT_SOL`.

---

## Step 7: Open valve and begin forward loading
At `PT_SOL`, the code opens the cartridge valve and begins the forward loading process.

Before moving, it checks whether either of these conditions is already met:

- pressure is above the load pressure target `LD_PRS`
- torque is above the load torque limit `LD_TQ`

If either condition is already satisfied, additional forward motion is not required.

---

## Step 8: Fast approach stage
The ram first advances at a fast rate using `FST_RPM`.

It continues while:

- torque is below `LD_TQ`
- position remains within the allowed range

### Intent
This is a fast approach stage used to close the gap and engage the cartridge efficiently.

### Stop condition
If torque reaches `LD_TQ`, the machine stops and ends the load sequence.

---

## Step 9: Slow final approach stage
If the fast stage ends without reaching torque limit, the routine switches to a slower rate using `LD_RPM`.

It continues while:

- pressure is below `LD_PRS`
- torque is below `LD_TQ`

### Intent
This is a controlled final seating stage.

### Final stop conditions
The load ends when either:

- pressure reaches `LD_PRS`, or
- torque reaches `LD_TQ`

When loading is complete, the code:

- stops the ram
- waits briefly
- closes the valve
- restores the original page
- turns trackball/manual control back on

---

# 3. Preload Pressure Behavior

## Purpose
After the cartridge has been loaded or before dispensing begins, the system can optionally establish preload pressure.

This helps the machine reach a predictable starting pressure before normal dispense motion begins.

## What preload does
The preload routine advances the cartridge drive slowly until the programmed preload pressure is reached.

At that point, the ram stops.

### Practical meaning
Preload is used to:

- remove slack in the system
- build initial material pressure
- create a more repeatable dispense start

### Why it matters
Without preload, the dispense start could be inconsistent because the system may still be mechanically loose or below target material pressure.

---

# 4. Dispense Start Behavior

## Purpose
When the cartridge drive turns on for production, the code uses the active cartridge settings and starts controlled forward motion for dispensing.

## What happens at dispense start
When the cartridge drive is turned on, the code:

- verifies the cartridge-drive state is acceptable
- loads the active settings
- optionally runs preload pressure if enabled
- opens the cartridge valve
- starts the ram forward at the commanded run rate

### Practical meaning
Dispense start is not completely independent from load. It assumes the cartridge has already been properly retracted, loaded, and prepared.

---

## 5. Dispense Stop Behavior

### Purpose
When dispensing ends, the system does not simply stop the ram and leave the cartridge drive unchanged. The stop sequence performs a controlled shutdown by closing the cartridge valve and starting the retract routine, if the cartridge is in a valid state to do so.

### What happens at dispense stop
When the cartridge drive turns off, the stop routine does two main things:

1. **Closes the cartridge valve output**
2. **Initiates retract / back-off behavior**

This means the system is intentionally transitioning out of dispense mode in a controlled way, rather than just stopping axis motion.

### Practical meaning
This controlled stop behavior helps leave the system in a better condition for the next cycle. Depending on the selected retract mode and settings, it can reduce residual pressure, pull material back slightly, or simply stop without any active back-off.

### Stop behavior options
The cartridge-drive stop behavior is controlled primarily by the **retract mode** setting `rLST`.

#### Option 1: Retract disabled
If retract mode is set to `0`, retract is disabled. In this case, the system still closes the cartridge valve at stop, but it does not apply an active retract or back-off action.

**Use when:**
- retract is not needed for the application
- pressure pullback is not desired
- the process is stable without a programmed back-off

#### Option 2: Time-based retract
If retract mode is set to `1`, the stop behavior uses a **retract duration**. In this mode, the cartridge drive backs off at the programmed retract rate for a fixed amount of time.

Relevant settings:
- **Retract Rate**: `rRATE`
- **Retract Duration**: `sSYRSBDR` / `SYRSBDR`

**Use when:**
- a consistent, repeatable pullback is desired
- the process responds well to a fixed reverse motion
- pressure feedback is less important than predictable timing

#### Option 3: Pressure-based retract
If retract mode is set to `2`, the stop behavior uses a **target pressure**. In this mode, the retract routine backs off until the cartridge pressure reaches the programmed retract target.

Relevant settings:
- **Retract Rate**: `rRATE`
- **Retract Target Pressure**: `stPRS` / `tPRS`

**Use when:**
- stopping at a pressure condition is more important than stopping after a fixed time
- the goal is to reduce residual material pressure to a known level
- process consistency depends on pressure state more than motion time

### Related settings that affect stop behavior
The stop/retract response can be shaped by these settings:

- **Retract Mode (`rLST`)** — selects whether retract is disabled, time-based, or pressure-based
- **Retract Rate (`rRATE`)** — sets how aggressively the ram backs off when retract is enabled
- **Retract Duration (`sSYRSBDR` / `SYRSBDR`)** — used for time-based retract mode
- **Retract Target Pressure (`stPRS` / `tPRS`)** — used for pressure-based retract mode

### Engineering note
From a controls standpoint, dispense stop is designed as a **state transition**, not just a motor stop. The system closes the valve and then applies the selected retract logic so the cartridge drive ends the cycle in a more controlled condition for the next operation.


---

# 6. Key Variables and Their Roles

## State and control variables
- `POS_VALC`: retracted-state confirmation used before load or dispense start
- `P2K_FNC`: manual cartridge function select
- `mP2K_GO`: execute selected manual function
- `DRFLAG`: affects door and light curtain behavior during the sequence
- `tPAGE`: saved page for UI restore after load

## Position variables
- `PT_CRT`: cartridge replacement or cartridge access position
- `PT_SOL`: controlled engagement / pressure-establish position

## Updated drive conversion
- Updated 6 oz and 12 oz drive: `2,200 counts/mm`
- `Plunger Travel (mm) = Motor Counts / 2,200`
- `Motor Counts = Plunger Travel (mm) × 2,200`
- Existing plunger travel-to-displacement conversion remains applicable because
  the plunger geometry is unchanged.

## Load tuning variables
- `FST_RPM`: fast initial load speed
- `LD_RPM`: slower final load speed
- `LD_TQ`: load torque limit
- `LD_PRS`: load pressure target
- `AN_ACT[P2A1]`: live pressure feedback used during the load sequence

## Dispense and retract settings
- `mP2KA_RT` / `sP2KA_RT`: cartridge-drive run rate
- `PPLD_PR` / `sPPLD_A`: preload pressure
- `mPPLD_EN` / `sPPLD_EN`: preload enable
- `mrRATE` / `rRATE`: retract rate
- `mSYRSBDR` / `sSYRSBDR`: retract duration
- `mtPRS` / `stPRS`: retract target pressure
- `rLST` / `mLST`: retract mode selection

---

# 7. Cartridge Drive CPK Testing and Process Setup

## Purpose

The cartridge-drive CPK setup establishes the dispense flow rate, fixed drive RPM, preload pressure, and retract settings as one coordinated process. The goal is to leave the cartridge at the correct pressure after each dispense so the next preload can complete as quickly as possible.

## Setup sequence

### Step 1: Determine the required flow rate

1. Perform a **10-second dispense**.
2. Weigh the dispensed material in grams.
3. Divide the measured weight by 10 to determine the actual flow rate in grams per second.

**Formula:**

`Flow Rate (g/s) = 10-Second Dispense Weight (g) / 10`

For a correctly tuned dispense, the weight produced during the 10-second shot should be **10 times the target flow rate in grams per second**.

**Example:**

- Target flow rate: `2.00 g/s`
- Required 10-second dispense weight: `20.00 g`

### Step 2: Establish the drive RPM

Adjust the cartridge-drive RPM until the 10-second dispense produces the required material weight and flow rate.

Once the correct flow rate has been achieved, the **Drive RPM becomes the fixed process setting** and should not be changed during the remaining CPK testing. Changes to preload or retract behavior should be made with their dedicated settings rather than by changing the established dispense RPM.

### Step 3: Set the preload pressure

Monitor the **normalized cartridge pressure** during the stable portion of the 10-second dispense.

Set the **Preload Pressure** equal to this normalized dispensing pressure. This causes the preload routine to prepare the cartridge at approximately the same pressure required during normal material flow.

Relevant settings:

- **Preload Pressure:** `PPLD_PR` / `sPPLD_A`
- **Preload Enable:** `mPPLD_EN` / `sPPLD_EN`

### Step 4: Tune the retract settings

Configure the retract behavior so the cartridge pressure at the end of the dispense settles as close as possible to the configured Preload Pressure.

Pressure-based retract is generally the most direct method because it allows the cartridge drive to retract until a defined pressure is reached. Time-based retract may also be used, but its duration and rate must be tuned until the resulting pressure matches the preload target.

Relevant settings:

- **Retract Mode:** `rLST` / `mLST`
- **Retract Rate:** `mrRATE` / `rRATE`
- **Retract Duration:** `mSYRSBDR` / `sSYRSBDR`
- **Retract Target Pressure:** `mtPRS` / `stPRS`

## Final setup relationship

The preferred setup maintains the following relationship:

`End-of-Dispense Pressure ≈ Preload Pressure ≈ Normalized Dispensing Pressure`

When these pressures are closely matched, the cartridge begins the next cycle near its required operating pressure. This minimizes the time spent rebuilding pressure during preload and provides a faster, more repeatable dispense start.

## CPK setup summary

1. Run a 10-second dispense and calculate the actual flow rate.
2. Adjust Drive RPM until the required 10-second weight is achieved.
3. Lock the established Drive RPM and do not use it for further process tuning.
4. Set Preload Pressure equal to the normalized pressure observed during the dispense.
5. Tune retract behavior so the dispense ends at approximately the same pressure as the preload target.
6. Verify that preload time is minimized and the dispense starts consistently.

---

# 8. Engineering Summary

The cartridge-drive logic separates cartridge handling into distinct phases:

1. **Retract / unload** to get the ram safely home
2. **Operator cartridge replacement** at a service position
3. **Load / re-engagement** at a controlled engagement position
4. **Preload pressure build** if enabled
5. **Dispense start and stop** with controlled state transitions
6. **CPK process setup** to coordinate flow rate, dispense RPM, preload pressure, and end-of-dispense pressure

This is good practice because the machine does not immediately pressurize at the operator service point. Instead, it allows access first, then moves to a second location for controlled seating and pressure build-up. During process setup, the dispense RPM is established from the required flow rate, while the preload and retract settings are tuned to minimize recovery time between dispenses.

For the updated 6 oz and 12 oz design, Programming must use the new conversion
of 2,200 motor counts per linear millimeter of plunger travel. The Cylinder
In-Place and Handle Down sensors will be incorporated as software interlocks.
Hardware safety requirements, pinch-point mitigation, and validation of the
revised material path remain open Engineering and Product Development items.

---

# 9. Plain-Language Summary

The cartridge-drive function works like this:

- retract the ram first
- move to a safe cartridge change location
- let the operator replace the cartridge
- verify safe conditions
- move to the controlled engage location
- drive forward quickly at first
- slow down and finish using pressure and torque
- optionally build preload pressure
- run normal dispensing at the established Drive RPM
- when dispensing stops, retract/back off to approximately the preload pressure
- begin the next dispense with minimal preload delay

---

# 10. Short Documentation Version

## Cartridge Drive Function

The cartridge-drive system supports unload, load, preload, dispense, and controlled retract behaviors. The ram must first be retracted before a cartridge can be loaded or before certain cartridge-drive actions are allowed. During load, the machine moves to a cartridge service position, pauses for operator replacement of the cartridge, and then moves to a controlled engagement position. The ram advances in stages using programmed torque and pressure limits to seat the cartridge. If enabled, preload pressure is established before normal dispensing begins. When dispensing stops, the system closes the valve and initiates retract behavior according to the programmed retract mode.

For CPK setup, a 10-second dispense is used to establish the required flow rate and fixed Drive RPM. The Preload Pressure is set equal to the normalized pressure observed during the dispense. The retract settings are then tuned so the cartridge ends the dispense at approximately the same pressure as the preload target. Matching these pressures minimizes preload time and improves dispense-start repeatability.
