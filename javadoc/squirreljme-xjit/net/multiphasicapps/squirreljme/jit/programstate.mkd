# net.multiphasicapps.squirreljme.jit.ProgramState
## Description

This contains the entire state of the program. The program consists of
multiple {@link BasicBlockZone}s. Each basic block as an entry state and
encompasses a set of instructions. Control flows from one basic block to
another depending on the output and input alias state. The program is parsed
in a queue order generating virtual instructions as needed for each region
of basic blocks for differing aliasing types.
## Fields
## Methods
## Inheritance
