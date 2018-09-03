# net.multiphasicapps.squirreljme.paths.NativePath
## Description

This is similar to {@link java.nio.file.Path} in that it is used to
represent how the native path system on a given system operates. Note that
these paths have no interaction with the host filesystem and as such it
is unknown if the specified paths are even valid.
Note that some methods are missing.
To convert a path to absolute, resolve from the root the other path to
make absolute \(since these classes only handle paths and know not what the
current directory is).
## Fields
## Methods
## Inheritance
