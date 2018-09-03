# net.multiphasicapps.io.datapipe.DataPipe
## Description

This is a data processor which is given input bytes and performs
transformation of the input and provides an output.
Data processors must be able to handle situations where partial information
and state is available, that is if there is not enough input available it
can continue when there is input.
This class is not thread safe.
{@squirreljme.error AC01 The input end of the pipe is closed.}
{@squirreljme.error AC02 Cannot offer or remove pipe bytes during
processing.}
{@squirreljme.error AC06 Internal pipe input and output may only be
performed during processing.}
{@squirreljme.error AC0a The pipe dual state has not been
statisfied \(input must be handled when the output is requested).}
## Fields
## Methods
## Inheritance
