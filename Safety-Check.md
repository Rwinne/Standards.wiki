# Tech Note: Skipping Specific Doors During Safety Check (While Still Enforcing Closed State)

## Summary
We needed to **exclude** the *Rear Left Door* and *Rear Right Door* from the **active SafetyCheck() test step**, while still requiring them to be **closed** before the Safety Check can pass. These doors must also remain part of normal runtime monitoring after the safety check completes.

This was accomplished by **skipping only the SafetyCheck() call** for these devices inside `runSafetyCheck(devices)`, instead of removing them from the device list built in `buildSafetyDevices()`.

---

## Why This Approach
There are multiple phases in the Safety Check flow:

1. **Input validation** (device input exists / configured correctly)
2. **Wait for closed state** (all safety devices must be closed)
3. **Active SafetyCheck() execution** (per-device safety validation routines)

If we remove the doors earlier (e.g., in `buildSafetyDevices()`), they would be skipped in **all three phases** — meaning the Safety Check could pass even if those doors are open.

By skipping them only in `runSafetyCheck()`:

- ✅ The doors are still validated and waited on (must be closed)
- ✅ The Safety Check does **not** execute `SafetyCheck()` for them
- ✅ Normal monitoring resumes afterward (via `StartSafetyMonitor()`)

---

## Code Change
**File:** `SafetyCheck.py`  
**Function:** `runSafetyCheck(devices)`

```python
def runSafetyCheck(devices):
    global timeout
    passed = True
    for device in devices:

        # Skip SafetyCheck for these doors (but they still must be closed earlier)
        displayName = device.Value.GetDisplayName()
        if displayName in ("Rear Left Door", "Rear Right Door"):
            continue

        passedParameter = device.Value.SafetyCheck(timeout).Passed
        if passedParameter is not None and passedParameter.Value is True:
            passed = passed and passedParameter.Value
        else:
            passed = False
            break

    return passed
