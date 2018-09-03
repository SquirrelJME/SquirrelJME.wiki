# net.multiphasicapps.squirreljme.os.generic.GenericBlob
## Description

This class supports reading the executable blob format.
Blobs are laid out similarly to ZIP files.
{@code
\[entries]
\[central index]
\[end header]
}
The entries are laid out as the following. All entries start on an aligned
address of 4.
{@code
\[... Align to 4 bytes ...]
\[byte\[]        : data...]
}
The central index is laid out in the following manner.
{@code
\[... Align to 4 bytes ...]
\[int: Central directory magic number]
\[???: Central index entries]
}
Each central index entry is of the following.
{@code
\[byte:  The entry type \(BlobContentType)]
\[byte:  The lower masked away bits of the entry size.]
\[short: The string in the string table for this entry name.]
\[short: The shifted offset where the entry's data position is.]
\[short: The shifted size of the entry.]
}
The end header is laid out in the following manner.
{@code
\[... Align to 4 bytes ...]
\[int: End header magic number]
\[int: The number of entries in the central index]
\[int: Bytes to subtract from the magic position to reach the central index]
}
## Fields
## Methods
## Inheritance
