# PIP sensor calibration — ifm OBF504

Use this procedure for a Part-in-Place (PIP) sensor whose output should turn **ON when the part is present**. Confirm the amplifier model and expected output logic before starting.

## Teach the sensor

Follow the machine’s safe setup procedure to prevent unexpected motion while placing and removing the part. Leave the fixture in its normal position throughout the teach cycle.

1. **Position the part.** Seat a representative production part in its normal detection position.
2. **Teach part present.** Hold **OUT on (+)** for about 3 seconds (more than 2 and less than 6 seconds), then release. Confirm the green LED stays on and the yellow LED flashes twice.
3. **Teach part absent.** Remove the part, leaving the empty fixture in place. Briefly press **OUT off (−)**. The green LED should remain on. The yellow LED now indicates the output state.

## Verify operation

Insert and remove the part several times. Check both the yellow output LED and the corresponding PIP input on the machine’s I/O screen.

| Fixture condition | Yellow LED | PIP input |
| --- | --- | --- |
| Empty | OFF | OFF |
| Part seated | ON | ON |

Resume automatic operation only after both states register consistently without flickering.

## Troubleshooting

- **Sensor enters manual adjustment during teach-in.** The signal difference between the two conditions is too small. Check the optics for contamination, verify alignment and part placement, then repeat the teach cycle.
- **LED switches correctly but the PIP input does not.** Verify the input assignment and wiring before changing sensitivity.
- **Teach cycle interrupted.** After 15 minutes without a button press, the amplifier returns to normal operation with the previous settings. Repeat both teach steps.

## Reference

[ifm OBF504 operating instructions, sections 6.1.1–6.1.3 (German PDF)](https://www.all4sps.com/mediafiles/Sonstiges/OBF504_1.pdf)
