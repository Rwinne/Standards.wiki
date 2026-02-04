# Solvent / Purge Timer Expiration Messaging

## General Rule
When the solvent/purge timer expires, the system should provide clear operator feedback via audible chirps and a message in **Messages from Controller**, even if purge cannot occur due to drawer position / control power state.

## Behaviors

### Timer Expires + Drawer Open
- Play **a couple alarm chirps**.
- Post a message in **Messages from Controller** indicating the **solvent/purge timer has expired** and the **drawer is open** (purge action requires the drawer to be positioned correctly).

### Timer Expires + No Control Power (Drawer in Intermediate Position)
- If the drawer is in a position where there is **no control power** when the purge timer expires:
  - Post a message in **Messages from Controller** stating the **drawers must be fully in or fully out to purge**.

## Notes
- Messaging should be explicit and operator-actionable (what happened + what to do next).
- Include drawer state context in the message where possible (e.g., *Open*, *No control power / intermediate*).
