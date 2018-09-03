# net.multiphasicapps.squirreljme.test.TestException
## Description

This is used to wrap an exception and record its family so that profiling
can be used for comparison. Stack traces are not recorded. This just places
the class family tree of the input exception to record compability between
exceptions. So if one system throws {@link ArrayIndexOutOfBoundsException}
it will be legal for {@link IndexOutOfBoundsException} but not the other way
around.
## Fields
## Methods
## Inheritance
