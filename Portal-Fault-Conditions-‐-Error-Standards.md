# Portal Fault Conditions – Error Standard (Portal)

## Error Table

| Category | Severity | Portal Message | Recovery |
|----------|----------|----------------|----------|
| Pneumatic | E-STOP | `<Mechanism> failed to <action> within time limit. Machine E-STOP.` | Clear obstruction/binding; verify air pressure; verify solenoid function; verify sensor state/alignment; then acknowledge in Portal to return to Cycle Stop. |

## Definitions

### Pneumatic Errors
Any errors where we use a solenoid to trigger movement (Z-Slides, Stops, Shutters) and there is a corresponding input related to the move finishing. The feedback input may confirm completion by turning ON (example: Z-Slide Down sensor ON) or turning OFF during the opposite move (example: Up move requires Down sensor OFF), depending on design.

### E-STOP Error
An error that kills control power immediately (usually safety related). The error will flash the red light of the light tower and sound the alarm. These errors must be acknowledged before the machine will recover back to Cycle Stop.
