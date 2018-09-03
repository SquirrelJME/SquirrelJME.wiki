# net.multiphasicapps.squirreljme.kernel.SystemInstalledSuites
## Description

This is the base class for access to suites which are installed on the
system. System suites cannot be changed because they are built into the
executable and are as such read-only. When a class is requested, the system
suites have priority. Each class still however only sees its own
resources.
The system suites can be accessed individually, however they are all
considered as a whole when classes are looked up.
## Fields
## Methods
## Inheritance
