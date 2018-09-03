# net.multiphasicapps.squirreljme.jit.base.JITConfig
## Description

This represents and stores the configuration which is used to configure
how the JIT generates code.
This class is serialized to a single string which is then stored in a
system property of the resultant executable so that at run-time the JIT may
be reconfigured to generate code for a target without requiring assistance.
{@squirreljme.property net.multiphasicapps.squirreljme.jit.factory=\(class)
This specifies an implementation of {@link JITOutputFactory} which is used
to generate the actual JIT code.}
## Fields
## Methods
## Inheritance
