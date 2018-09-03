# net.multiphasicapps.squirreljme.jit.mips.StackSlotOffsets
## Description

This class is used to store the offsets for each slot which exists on the
stack. 
If a 64-bit value is set and a 32-bit value is not set then the 32-bit
value will be set from the 64-bit one \(with potential offset). Otherwise
if the 64-bit offset is set after a 32-bit one a new position will be
used because there is no room to store a value without overwriting
adjacent space.
Generally these offsets are shared across the entire method so that
shuffling is not required.
## Fields
## Methods
## Inheritance
