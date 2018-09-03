# net.multiphasicapps.imagereader.xpm.\_\_CharStripper\_\_
## Description

This is a character stripper which is used to remove C/C++ comments and
return the series of strings between curly braces. This does not perform
tokenization to remain as simple and as fast as possible, so XPM images
which use the preprocessor will likely not load properly. The decoder
generally assumes that the XPM is well formed.
If a comma appears inside of the string array, then the character that would
be returned in its place is {@link #END\_OF\_LINE} character. This is becaus
e
XPM is a line based format.
## Fields
## Methods
## Inheritance
