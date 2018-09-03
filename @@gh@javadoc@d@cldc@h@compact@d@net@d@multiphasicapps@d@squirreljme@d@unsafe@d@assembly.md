# net.multiphasicapps.squirreljme.unsafe.Assembly
## Description

This class contains special static methods which are translated by the
native compiler to support special actions. The purpose of this class is to
have inline assembly along with Java code.
All methods in this class are unsafe and are used by the native compiler to
assist Java code in performing actions that it should not be performed.
The native compiler is required to place checks before the generated
assembly code to see if the current code is executing in the kernel space,
if it is not then an exception is thrown.
{@squirreljme.error ZZ04 Non-translated assembly generator
invocation.}
## Fields
## Methods
## Inheritance

 * Superclass: [Object](@@gh@javadoc@d@cldc@h@compact@d@net@d@multiphasicapps@d@squirreljme@d@unsafe@d@..@d@..@d@..@d@..@d@java@d@lang@d@object)