## Shutters

When shutters are present, any and all motion commands must check shutter status before attempting movement.

This includes Shot Test, manual moves, automatic cycle moves, and any other commanded motion. If shutter status is not valid, movement must be blocked and the operator must be notified.