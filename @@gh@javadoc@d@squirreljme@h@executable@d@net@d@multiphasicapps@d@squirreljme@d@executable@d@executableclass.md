# net.multiphasicapps.squirreljme.executable.ExecutableClass
## Description

This represents a class which has been loaded into memory. The class here
could be internal to SquirrelJME's binary and always exists in compiled
form. If not, then it could be the result of a JIT compilation as needed.
Since it is system and target specific this must be handled by the kernel
implementation because there cannot be a standard common way to have a base
class managed the same when systems can be completely different. Note that
this representation of a class can be shared among many processes.
## Fields
## Methods
## Inheritance
