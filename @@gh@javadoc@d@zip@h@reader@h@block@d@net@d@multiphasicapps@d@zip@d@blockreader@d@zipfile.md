# net.multiphasicapps.zip.blockreader.ZipFile
## Description

This provides abstract access to a ZIP file.
If the used {@link SeekableByteChannel} is to be used by other threads which
are not treating it as a ZIP file then locking must be performed on it,
otherwise the position may get invalidated and undefined behavior shall
occur.
## Fields
## Methods
## Inheritance
