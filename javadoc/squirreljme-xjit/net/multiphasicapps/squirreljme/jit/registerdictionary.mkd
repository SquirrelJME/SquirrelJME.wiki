# net.multiphasicapps.squirreljme.jit.RegisterDictionary
## Description

This register dictionary contains the registers that are available for
usage in the target architecture. This contains information needed for
storing saved, temporary, argument, and other special registers.
All {@link Set}s used in this class must be ordered \(insertion order in
{@link LinkedHashSet} for example) in that every iteration must return the
register in the sequence.
If a CPU uses registers that contain both floating point and integer
values then the register sets should return the same set of registers.
## Fields
## Methods
## Inheritance
