<div style="color: white;">

# SVX

|                      | Motor Speed (RPM) | Syringe Pressure (psi) |
|----------------------|-------------------|-------------------------|
| Front Panel Gauges   | N/A               | 0–60                    |
| Setup Tree Range     | Variable          | 0–60                    |

---

**Note:**  
The RPMs can vary based on encoders.  
To verify the correct RPM range, type the following into the terminal while in Manual Mode:

`XQ#RTCALC,5`

Wait about a minute. The max RPMs will print in the **Messages From Controller** window.

---

**Important:**  
The syringe for the SVX should be on a solenoid.  
**Do not** set the pressure option in the setup tree to **"Always On"** — this will cause material to dump from the syringe (no stopcock mechanism).  

Use only these options in the setup tree:  
- `"Always Off"`  
- `"On When Dispensing"`

---

Syringe pressure should turn **off** at the end of a dispense and **before suckback begins**.

---

**Plugin Requirement:**  
The **SVX speed must be adjustable via a plugin**, allowing the operator to modify the motor speed dynamically during a dispense path if desired.

</div>
