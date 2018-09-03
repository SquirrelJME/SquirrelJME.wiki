# java.lang.\_\_CanSetPrintStream\_\_
## Description

This is an internal {@link PrintStream} which can have the target stream
it writes to changed. This is to prevent abuse of using reflection to
change final values. Due to the potential to have extremely aggressive
optimization and romization, having it not do this would be dangerous
because in fully optimized code, the finals will NEVER change regardless
of how many times stream setting is called.
## Fields
## Methods
## Inheritance
