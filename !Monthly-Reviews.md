<div style="color: white;">

# September 2025 – Programming QA Summary

Here is a quick overview of the issues found in **QA throughout September**.  
These items can be addressed quickly with a little more **attention and follow-through** in daily programming and debug work.

---

## Minor Items (Quick Wins)

These are small but important corrections that can be implemented immediately:

- Exhaust timers and **PVA logos** must match the **machine type**.  
- **Atom Air** range incorrect in Setup Tree — should be **0.0–10.0**.  
- **K-Factor** range max should be **1.5 per spec**.  
- **Conveyor Width Adjust** limits need to be updated: currently **59–217 mm**, should be **50–600 mm**.

> ✅ **Goal:** Ensure all Setup Tree parameters match the official machine specification prior to QA release.

---

## Items to Verify / Test

These issues require quick validation to confirm behavior and alignment with the spec:

- Valve width measurement off by **45 mm** from expected spec value.  
- Tip Change location may move **out of bounds**.  
- **Command Errors (9 and 11)** appearing during operation.  
- **Board Stop** not faulting when a pneumatic error occurs.  
- Verify **error messages** display correctly and match intended fault behavior.  
- **Height Offset plugin** not skipping parts as described.  
- **Head 2 / Head 3 valve assignment** and missing **Head 3 output** in Setup Tree.

> ⚙️ **Action:** Perform targeted validation on these systems to confirm correct operation and resolve configuration mismatches.

---

## Key Takeaways

- Most findings stem from **template carryover** or **spec mismatches** that can be corrected with a single edit or verification step.  
- Continued focus on **spec alignment** (Setup Tree ranges, timers, motion limits) will significantly reduce QA findings.  
- Encourage developers to **cross-check all programmable parameters** against the current machine specification before debug or release.

---

## Next Steps

- Update templates for Delta 8 and Custom builds with corrected **Exhaust**, **Atom Air**, and **range limits**.  
- Verify all parameter ranges and fault conditions match current specs.  
- Keep reinforcing attention to detail in Setup Tree configuration and labeling.  
- Use October to close these easy wins and strengthen programming consistency across all platforms.

---

*Compiled by Programming / QA – September 2025*  
*Prepared by: Ryan Winne*  

</div>
