# net.multiphasicapps.squirreljme.jit.StackSlotOffsets
## Description

This class is used to store the offsets for each slot which exists on the
stack. 
If a value with a higher length is specified before one of a lower length
then any set of a value with a lower length will have no effect and return
the associated offset of the higher length.
Generally these offsets are shared across the entire method so that
shuffling is not required.
## Fields
## Methods
## Inheritance
