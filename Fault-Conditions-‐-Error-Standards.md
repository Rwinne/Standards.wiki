# Portal Fault Conditions – Error Standard (Portal)

## Error Table

| Category | Error Description | Severity | Recovery Procedure |
|----------|-------------------|----------|--------------------|
| Pneumatic | `<Mechanism> did not reach the expected position in time.` | E-STOP | Acknowledge Error. Portal recovers to Cycle Stop. |
| Motion | `<Axis> has a position error (the servo cannot hold/track the commanded position).` | E-STOP | Acknowledge Error. Portal recovers to Cycle Stop. |
| Motion | `<Axis> hit the forward travel limit.` | E-STOP | Acknowledge Error. Portal recovers to Cycle Stop. |
| Motion | `<Axis> hit the reverse travel limit.` | E-STOP | Acknowledge Error. Portal recovers to Cycle Stop. |
| Motion | `A motion axis did not settle within the required tolerance (movement is not stable).` | E-STOP | Acknowledge Error. Portal recovers to Cycle Stop. |
| Motion | `A commanded move was outside the allowed travel range.` | E-STOP | Acknowledge Error. Portal recovers to Cycle Stop. 
| Barcode Scanner | `Barcode scanner reported an internal error.` *(Error code available: `<code>`)* | E-STOP | Acknowledge Error. Portal recovers to Cycle Stop. |
| Barcode Scanner | `Barcode was not read within the allowed time (scanner timeout).` | E-STOP | Acknowledge Error. Portal recovers to Cycle Stop. |
| Barcode Scanner | `Barcode reader error occurred.` *(System error code may be logged/displayed as `1160 + <scanner error code>`)* | E-STOP | Acknowledge Error. Portal recovers to Cycle Stop. |
| Needle Calibration | `Needle calibration could not start because calibration sensors are not in the expected state (one or more sensors appear blocked / not ready).` | E-STOP | Acknowledge Error. Portal recovers to Cycle Stop. |
| Needle Calibration | `Needle calibration failed because no calibration readings were taken (NCAL = 0).` | E-STOP | Acknowledge Error. Portal recovers to Cycle Stop. |
| Needle Calibration | `Needle calibration failed because the crosshair reference data is missing/invalid.` | E-STOP | Acknowledge Error. Portal recovers to Cycle Stop. |
| Needle Calibration | `Needle calibration failed because the sensor reference data is missing/invalid.` | E-STOP | Acknowledge Error. Portal recovers to Cycle Stop. |
| Needle Calibration | `Needle calibration failed during the Z calibration move (travel limit or unexpected Z condition reached).` | E-STOP | Acknowledge Error. Portal recovers to Cycle Stop. |
| Needle Calibration | `Needle calibration failed during the Y calibration move (travel limit reached before expected sensor transition).` | E-STOP | Acknowledge Error. Portal recovers to Cycle Stop. |
| Needle Calibration | `Needle calibration failed during the X calibration move (travel limit reached before expected sensor transition).` | E-STOP | Acknowledge Error. Portal recovers to Cycle Stop. |
| Needle Calibration | `Needle calibration failed because the Z result was out of tolerance (deviation too large).` | E-STOP | Acknowledge Error. Portal recovers to Cycle Stop. |
| Needle Calibration | `Needle calibration failed because the Y result was out of tolerance (deviation too large).` | E-STOP | Acknowledge Error. Portal recovers to Cycle Stop. |
| Needle Calibration | `Needle calibration failed because the X result was out of tolerance (deviation too large).` | E-STOP | Acknowledge Error. Portal recovers to Cycle Stop. |
| Laser Height | `Laser did not return a height reading in time (Laser Timeout).` | E-STOP | Acknowledge Error. Portal recovers to Cycle Stop. |
| Laser Height | `Laser height reading was out of the allowed deviation (or part height check failed) and the operation is set to "Error" instead of "Skip".` | E-STOP | Acknowledge Error. Portal recovers to Cycle Stop. |
| Laser Height | `Laser height tracking exceeded the allowed number of parts (internal part index out of range).` | E-STOP | Acknowledge Error. Portal recovers to Cycle Stop. |
| Laser Height | `Laser height recall was requested for a part that was never recorded (recall index out of range).` | E-STOP | Acknowledge Error. Portal recovers to Cycle Stop. |







## Definitions

### Pneumatic Errors
Any errors where we use a solenoid to trigger movement (Z-Slides, Stops, Shutters) and there is a corresponding input related to the move finishing. The feedback input may confirm completion by turning ON (example: Z-Slide Down sensor ON) or turning OFF during the opposite move (example: Up move requires Down sensor OFF), depending on design.

### E-STOP Error
An error that kills control power immediately (usually safety related). The error will flash the red light of the light tower and sound the alarm. These errors must be acknowledged before the machine will recover back to Cycle Stop.
