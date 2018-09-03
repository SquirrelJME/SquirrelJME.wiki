# net.multiphasicapps.squirreljme.jit.JITMethodWriter
## Description

This interface is used by the class writer to write output logic to the
resulting native machine code generator.
The JIT itself converts the stack based machine to a completely register
based machine. As such, stack variables are offset by the number of local
variables meaning that if any value is greater than {@code maxlocals} then
it is a temporary stack item.
## Fields
## Methods
## Inheritance
