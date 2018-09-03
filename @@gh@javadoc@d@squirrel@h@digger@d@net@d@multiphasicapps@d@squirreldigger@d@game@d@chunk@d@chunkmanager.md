# net.multiphasicapps.squirreldigger.game.chunk.ChunkManager
## Description

This class is used to manage chunks which may be cached, loaded, and stored
by the game.
Chunk IDs are stored as a single integer value with their position encoded
in the integer data. This means that there is a limit of 1024x1024x1024
chunks.
Players and entities use the {@link Chunk} class to access chunk data and to
potentially modify those chunks.
Internally a semi-weak mapping of chunk data is mapped to the chunk
references. If an iteration detects that a chunk is not loaded then it will
be flushed to the disk and removed. If a chunk is requested and it is
cached on the disk, it will be read.
## Fields
## Methods
## Inheritance

 * Superclass: [Object](@@gh@javadoc@d@squirrel@h@digger@d@net@d@multiphasicapps@d@squirreldigger@d@game@d@chunk@d@..@d@..@d@..@d@..@d@..@d@..@d@cldc@h@compact@d@java@d@lang@d@object)
