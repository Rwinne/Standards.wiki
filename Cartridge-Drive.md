# Cartridge Drive Reload / Load Function Overview

## Purpose
This document explains how the cartridge drive reload and load sequence works on the PVAPortal E2O system. It is intended for engineering, controls, and documentation use.

## What the reload / load function does
The reload / load function is used to:

- confirm the cartridge drive is fully retracted before loading
- move the machine to a safe cartridge service position
- allow the operator to replace or reload the cartridge
- move to a controlled engagement position
- drive the ram forward in a controlled way using torque and pressure feedback

## High-level sequence
1. Unload / Retract
2. Operator replaces cartridge
3. Load
4. Re-establish preload pressure as needed
5. Resume normal dispensing

## Core rule before load
The load routine requires the cartridge drive to already be retracted.

If `POS_VALC = 0`, the routine stops and displays:

> Cartridge Drive Needs to be Retracted

This prevents the ram from trying to engage a new cartridge while it is still forward.

## Manual cartridge functions
In manual mode, the cartridge system supports these functions:

- preload pressure
- pressure release
- load
- unload

These are selected with `P2K_FNC` and executed with `mP2K_GO = 1`.

## Detailed load sequence

### 1. Verify retracted state
The routine first checks `POS_VALC`.

- If the cartridge drive is not retracted, load is blocked.
- If it is retracted, the routine continues.

### 2. Save current page and disable manual motion
The code stores the current page in `tPAGE`, turns off trackball control, and closes access-related logic before automatic motion begins.

### 3. Move to cartridge service position
The machine compares its current position to `PT_CRT`.

If it is not already near that point, it:

- performs a safe Z move
- raises axes as needed
- moves to `PT_CRT`

**Interpretation:** `PT_CRT` is the cartridge replacement or cartridge access position.

### 4. Pause for operator cartridge replacement
At the cartridge position, the program pauses the sequence and prompts the operator to perform the cartridge replacement step.

Typical operator actions are:

- enable light curtain bypass if required
- replace the cartridge
- press Continue

The sequence uses `DRFLAG = 0` during this operator-access stage.

### 5. Verify clamp condition
Before proceeding, the code checks the clamp input.

- If the clamp condition is wrong, the routine branches to a warning.
- If the clamp condition is acceptable, loading continues.

### 6. Move to controlled engagement position
After operator confirmation, the routine restores motion state and moves to `PT_SOL`.

**Interpretation:** `PT_SOL` is the controlled cartridge engagement position where the ram can safely re-seat the cartridge and build pressure.

### 7. Open valve and begin forward loading
At `PT_SOL`, the code opens the valve and starts the forward loading process.

Before moving, it checks whether either of these is already true:

- pressure is above the load pressure target `LD_PRS`
- torque is above the load torque limit `LD_TQ`

If either condition is already met, additional forward motion is not required.

### 8. Fast approach stage
The ram first advances at a fast rate using `FST_RPM`.

It continues while:

- torque is below `LD_TQ`
- position remains within the allowed range

If torque reaches `LD_TQ`, the machine stops and ends the load sequence.

### 9. Slow final approach stage
If the fast stage ends without reaching torque limit, the routine switches to a slower rate using `LD_RPM`.

It continues while:

- pressure is below `LD_PRS`
- torque is below `LD_TQ`

The load ends when either:

- pressure reaches `LD_PRS`, or
- torque reaches `LD_TQ`

When loading is complete, the code:

- stops the ram
- waits briefly
- closes the valve
- restores the original page
- turns trackball/manual control back on

## Relationship to unload and dispensing
The intended cartridge-handling flow is:

### Unload / Retract
The unload routine retracts the ram until the home condition is met and sets the state needed for the next load sequence.

### Load
The load routine:

- verifies the ram is retracted
- moves to the cartridge service point
- allows operator replacement
- moves to the controlled engagement point
- seats the cartridge using torque and pressure feedback

### Dispense start
When dispensing starts, the machine can optionally re-establish preload pressure before normal cartridge-drive motion begins.

### Dispense stop
When dispensing stops, the cartridge-drive logic initiates retract behavior.

## Key variables

### State and control
- `POS_VALC`: retracted-state confirmation used before load or dispense start
- `P2K_FNC`: manual cartridge function select
- `mP2K_GO`: execute selected manual function
- `DRFLAG`: affects door and light curtain behavior during the sequence
- `tPAGE`: saved page for UI restore after load

### Positions
- `PT_CRT`: cartridge replacement or cartridge access position
- `PT_SOL`: controlled engagement / pressure-establish position

### Load tuning
- `FST_RPM`: fast initial load speed
- `LD_RPM`: slower final load speed
- `LD_TQ`: load torque limit
- `LD_PRS`: load pressure target
- `AN_ACT[P2A1]`: live pressure feedback used during the load sequence

### Dispense and retract settings
- `mP2KA_RT` / `sP2KA_RT`: cartridge-drive run rate
- `PPLD_PR` / `sPPLD_A`: preload pressure
- `mPPLD_EN` / `sPPLD_EN`: preload enable
- `mrRATE` / `rRATE`: retract rate
- `mSYRSBDR` / `sSYRSBDR`: retract duration
- `mtPRS` / `stPRS`: retract target pressure
- `rLST` / `mLST`: retract mode selection

## Engineering summary
The routine is designed to separate two different functions:

1. safe operator access for cartridge replacement
2. controlled mechanical re-engagement of the cartridge ram

This is good practice because the machine does not immediately pressurize at the operator service point. Instead, it allows access first, then moves to a second position for controlled seating and pressure build-up.

## Plain-language summary
The cartridge reload / load sequence works like this:

- retract the ram first
- move to a safe cartridge change location
- let the operator replace the cartridge
- verify safe conditions
- move to the controlled engage location
- drive forward quickly at first
- slow down and finish using pressure and torque
- stop when the cartridge is properly seated
- restore the machine to normal manual control
