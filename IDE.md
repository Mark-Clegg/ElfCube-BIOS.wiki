All functions can be executed by inserting the BIOS_???? macro, or by a call/scal to the given address. Parameters are either in-line or via the accumulator (D) or registers as specified for the specific call.

## BIOS_IDEIdentityString

Returns the address of the current IDE devices Model Identity string in RE

## BIOS_IDESectorCount

Returns the address of the 32 bit integer containing teh number of 512 byte sectors on the drive

## BIOS_IDEReadSector

Reads a sector into memory at the address pointed to by RE. RD should point to the 32 bit sector number

## BIOS_IDEwRITESector

Writes a sector from memory from the address pointed to by RE. RD should point to the 32 bit sector number
