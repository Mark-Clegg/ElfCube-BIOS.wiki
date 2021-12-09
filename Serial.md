# Serial Routines

All functions can be executed by inserting the BIOS_???? macro, or by a call/scal to the given address. Parameters are either in-line or via the accumulator (D) or registers as specified for the specific call.

## BIOS_SerialRead ($FFFA)

Waits for a single character to be received from teh UART and return it in D

## BIOS_SerialCount ($FFF7)

Returns the numbre of characters currently held in the UART receive buffer

## BIOS_SerialWrite ($FFF4)

Writes the character in D to the UART (D is preserved)

## BIOS_SerialWriteImmediate ($FFF1)

Writes the next byte following the call to the UART (returns with the transmitted character in D)

## BIOS_SerialWriteHex ($FFEE)

Writes the character in D to the UART as two hexadecimal digits (D is preserved)

## BIOS_SerialWriteHexImmediate ($FFEB)

Writes the next byte following the call to the UART as two hexadecimal digits (returns with the byte transmitted in D)

## BIOS_SerialWriteString ($FFE8)

Writes the ASCIIZ string starting at the address in RE to the UART. Returns with RE pointing to the next byte after the null terminator.

## BIOS_SerialWriteStringAt

Writes the ASCIIZ string starting at the address following the call. Returns with RE pointing to the next byte after the null terminator.

## BIOS_SerialWriteStringImmediate ($FFE5)

Writes the ASCIIZ string immediately following the call to the UART.
