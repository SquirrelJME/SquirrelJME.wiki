# net.multiphasicapps.squirreljme.unsafe.PrivilegedAssemblyError
## Description

This exception is thrown when the check to see if the code is currently
executing in kernel space fails before a block of assembly code is
executed.
This error could potentially be handled in driver code in situations where
if assembly code is not available it can fallback to another means of
execution.
## Fields
## Methods
## Inheritance

 * Superclass: [Error](@@gh@javadoc@d@cldc@h@compact@d@net@d@multiphasicapps@d@squirreljme@d@unsafe@d@..@d@..@d@..@d@..@d@java@d@lang@d@error)