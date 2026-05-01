# Vision Setup Responsibility

## Purpose

This document defines who is responsible for setting up vision on machines based on the type of fiducial correction, fiducials, and inspections required.

## Responsibility Summary

| Machine Vision Type | Responsible Group |
|---|---|
| XY Fiducial Correction with Standard SMEMA Etched Marks | Programming |
| Custom Fiducials | Vision Engineering |
| Vision Inspections | Vision Engineering |
| Any non-standard vision setup | Vision Engineering |

## Programming Responsibility

Programming is responsible for setting vision only on machines that use:

- XY Fiducial Correction
- Standard SMEMA etched fiducial marks

For all other vision-related setups, Programming should coordinate with the assigned Vision Engineer.

## Vision Engineering Responsibility

Vision Engineers are responsible for setting vision on machines that include:

- Custom fiducials
- Vision inspections
- Any vision setup outside of standard SMEMA etched marks

## Communication Procedure

When a machine is ready for vision setup, Programming should notify the assigned Vision Engineer using the machine’s official email chain.

The assigned Vision Engineer should also use the machine’s official email chain to notify all involved parties when the vision setup is complete.

## Assigned Vision Engineer

The name of the assigned Vision Engineer should be listed in both of the following locations:

- The front page of the machine’s Blue Book
- The machine specification document located in the Blue Book

## Locating Vision Information

Information about the type of vision required for the machine should be found in the machine specification document included in the machine’s Blue Book.

This specification document is also available on the server.

The machine specification is an Excel macro-enabled document and typically follows one of these naming formats:

- `X####.xlsm`
- `X####R#.xlsm`

Where:

| Symbol | Meaning |
|---|---|
| `X` | A letter |
| `#` | A number digit |
| `R` | The letter R, used for revision jobs |

## Server Locations

The machine specification document is located in one of the following server paths:

- `\\pva.local\shared\Projects\Machines\XXXX####\X####\Doc`
- `\\pva.local\shared\Projects\Machines\XXXX####\X####R#\Doc`

## Vision Section Examples

### Standard SMEMA Fiducials

The machine specification should identify when the machine uses standard SMEMA etched fiducials.

Programming is responsible for setting vision in this case.


### Custom Fiducials

The machine specification should identify when the machine uses custom fiducials.

Vision Engineering is responsible for setting vision in this case.


## Drawing Information

Additional information about the related drawings will be added once available.