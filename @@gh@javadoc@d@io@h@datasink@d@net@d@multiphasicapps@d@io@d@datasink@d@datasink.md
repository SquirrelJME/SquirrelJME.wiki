# net.multiphasicapps.io.datasink.DataSink
## Description

This is a data sink which consumes bytes.
Bytes cannot be added to the sink while processing is being performed \(that
is the processor cannot add more bytes).
This class is not thread safe.
{@squirreljme.error AA01 Cannot add more bytes because the input has been
completed.}
{@squirreljme.error AA02 Cannot add more bytes because the sink is
currently processing data.}
{@squirreljme.error AA05 Cannot accept bytes when processing is not being
performed.}
## Fields
## Methods
## Inheritance
