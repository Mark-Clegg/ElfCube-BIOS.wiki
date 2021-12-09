# Reset Routines

All functions can be executed by inserting the BIOS_???? macro, or by a call/scal to the given address. Parameters are either in-line or via the accumulator (D) or registers as specified for the specific call.

## BIOS_Reset ($FFFD)

Resets X and P to $0 and performs a long branch to $0000 effecting a system reset.

On startup, Elf-Cube BIOS saves all registers to RAM, so BIOS_Reset can be used as a debugging aid, allowing registers to be examined at the time of the reset.
