# Degas Behavior and Ready Mode Logic

## General Rule
A tank is considered **Degassed** only if the **Degas routine** runs for the **entire duration of the Degas Timer**. This can occur in **Manual Mode** or **Ready Mode**.

## When Degas Triggers
A degas will trigger when **either** of the following is true:

- **Manual Mode:** Operator initiates a degas trigger  
**OR**
- **Ready Mode:** All of the following conditions are met:
  - Tank is **Not Degassed**
  - Tank is **Not Refilling**
  - Tank material level is **Good**
  - **Degas is Enabled**

## When a Tank is No Longer Considered Degassed
A tank will remain **Degassed** until any of the following occur:

- Machine is **Powered Up**
- A new **Manual** or **Ready Mode** degas routine begins
- Tank begins a **Refill** routine

## Summary
If the machine remains in **Ready Mode** and a tank is considered **Degassed**, it will **not** run another Ready Mode degas routine until **after a refill is completed**.

## Notes
- The tank **does run vacuum during Refill**, but that time **does not count** toward the Degas Timer.

---

# Auto Crossover Requirements

## General Rule
Implement an **Auto Crossover** that forces a crossover **every X hours** (configurable).

## Behavior
- On Auto Crossover:
  - The **Non-Active Tank** will be **refilled and degassed**
  - The **Non-Active Tank** should stay **depressurized**, with **vacuum off**

## Readiness Requirement
- Ensure the **Non-Active Tank is repressurized** *before* the Auto Crossover timer expires:
  - Perform repressurization **just before** the timer expires
  - This ensures **one tank is always ready**

## Vacuum Validation
- Add a **minimum vacuum pressure** setup option to confirm material is actually degassing.
- If the system does **not** reach the minimum vacuum pressure:
  - Trigger an **error**

## HMI Display
- Display the **time remaining before auto crossover** while in Auto Mode.

---

# 55 Gallon Drum Notifications

## Drum Low
- When drums are **Low**:
  - Show message on **LOCA HMI**
  - Flash **red** light on the light tower
  - Do **not** interrupt process
  - Do **not** sound audible alarm

## Drum Empty
- When drums are **Empty**:
  - Flash **red** light on the light tower
  - Sound audible alarm **every ~30s** (configurable in setup)

## Escalated Empty Condition
- When all are true:
  - 55-gallon drums are **Empty**
  - 10-gal tank is **Empty**
  - One of the 2-gal tanks is **Empty**
- Alarm should trigger more frequently:
  - **every 5s** (configurable)

---

# Ready Mode Refill Logic

## Tank X Refill Conditions
Tank X will run a refill routine when all of the following are true:

- Tank **X1 is not empty**
- Tank **X is Enabled**
- And one of the following is true:
  - Tank X Level is **Empty**
  - Tank X Level is **Less Than 80%** **and** Tank X is **Not Active**
