# Cartridge Drive Function Overview

## Purpose
This document explains the full cartridge-drive behavior for the PVAPortal E2O system, not just the load routine. It is intended for engineering, controls, service, and documentation use.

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

## Manual cartridge functions
In manual mode, the cartridge-drive system supports these selectable functions:

- preload pressure
- pressure release
- load
- unload

These are selected with `P2K_FNC` and executed when `mP2K_GO = 1`.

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

### Interpretation
`PT_CRT` appears to be the **cartridge replacement or cartridge access position**.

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

### Interpretation
`PT_SOL` appears to be the **controlled engagement / pressure-establish position**.

This is likely separate from the service position on purpose.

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

# 5. Dispense Stop Behavior

## Purpose
When dispensing ends, the system does not simply stop the ram and do nothing else. It also performs a controlled shutdown of the cartridge-drive behavior.

## What happens at dispense stop
When the cartridge drive turns off, the code:

- closes the cartridge valve output
- initiates retract / back-off behavior

### Practical meaning
This helps leave the system in a better state for the next cycle and may reduce unwanted residual pressure depending on retract settings.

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

# 7. Engineering Summary

The cartridge-drive logic separates cartridge handling into distinct phases:

1. **Retract / unload** to get the ram safely home
2. **Operator cartridge replacement** at a service position
3. **Load / re-engagement** at a controlled engagement position
4. **Preload pressure build** if enabled
5. **Dispense start and stop** with controlled state transitions

This is good practice because the machine does not immediately pressurize at the operator service point. Instead, it allows access first, then moves to a second location for controlled seating and pressure build-up.

---

# 8. Plain-Language Summary

The cartridge-drive function works like this:

- retract the ram first
- move to a safe cartridge change location
- let the operator replace the cartridge
- verify safe conditions
- move to the controlled engage location
- drive forward quickly at first
- slow down and finish using pressure and torque
- optionally build preload pressure
- run normal dispensing
- when dispensing stops, retract/back off again as programmed

---

# 9. Short Documentation Version

## Cartridge Drive Function
The cartridge-drive system supports unload, load, preload, and dispense behaviors. The ram must first be retracted before a cartridge can be loaded or before certain cartridge-drive actions are allowed. During load, the machine moves to a cartridge service position, pauses for operator replacement of the cartridge, then moves to a controlled engagement position. The ram advances in stages using programmed torque and pressure limits to seat the cartridge. If enabled, preload pressure is then established before normal dispensing begins. When dispensing stops, the system closes the valve and initiates retract behavior according to the programmed retract mode.
