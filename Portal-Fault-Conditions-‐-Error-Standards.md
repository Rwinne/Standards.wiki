# Portal Fault Conditions – Error Standard (Portal)

## Error Table

| Category | Error Description | Severity | Recovery Procedure |
|----------|-------------------|----------|--------------------|
| Pneumatic | `<Mechanism> did not reach the expected position in time.` | E-STOP | Acknowledge Error. Portal recovers to Cycle Stop. |
| Motion | `<Axis> has a position error (the servo cannot hold/track the commanded position).` | E-STOP | Acknowledge Error. Portal recovers to Cycle Stop. |
| Motion | `<Axis> hit the forward travel limit.` | E-STOP | Acknowledge Error. Portal recovers to Cycle Stop. |
| Motion | `<Axis> hit the reverse travel limit.` | E-STOP | Acknowledge Error. Portal recovers to Cycle Stop. |
| Motion | `A motion axis did not settle within the required tolerance (movement is not stable).` | E-STOP | Acknowledge Error. Portal recovers to Cycle Stop. |
| Motion | `A commanded move was outside the allowed travel range.` | E-STOP | Acknowledge Error. Portal recovers to Cycle Stop. |





## Definitions

### Pneumatic Errors
Any errors where we use a solenoid to trigger movement (Z-Slides, Stops, Shutters) and there is a corresponding input related to the move finishing. The feedback input may confirm completion by turning ON (example: Z-Slide Down sensor ON) or turning OFF during the opposite move (example: Up move requires Down sensor OFF), depending on design.

### E-STOP Error
An error that kills control power immediately (usually safety related). The error will flash the red light of the light tower and sound the alarm. These errors must be acknowledged before the machine will recover back to Cycle Stop.
