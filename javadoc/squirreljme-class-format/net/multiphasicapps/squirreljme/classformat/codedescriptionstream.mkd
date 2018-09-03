# net.multiphasicapps.squirreljme.classformat.CodeDescriptionStream
## Description

This interface is called during the parsing of the code attribute within
a method. In most cases all methods should operate as if they do not require
their input state to be changed.
However as an exception to this there is potential for states to be
transitioned where multiple methods are called per instruction. When this
occurs {@link #transitionState\()} will be called.
## Fields
## Methods
## Inheritance
