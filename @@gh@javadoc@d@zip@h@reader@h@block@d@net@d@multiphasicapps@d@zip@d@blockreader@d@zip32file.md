# net.multiphasicapps.zip.blockreader.Zip32File
## Description

This represents a standard ZIP file.
32-bit ZIPs may only have 65k entries max and are limited to 4GiB in size,
individual files with their header information cannot exceed 4GiB also.
Multi-part ZIPs are treated as single part ZIP files, attempting to read
entries which are split between archives will result in
{@link IOExceptions}.
## Fields
## Methods
## Inheritance
