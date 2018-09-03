# 2017/08/01

## 00:17

A new month is now.

## 11:06

Ok so I have this idea, basically virtual instructions or logical
instructions. Basically the byte code is kind of simple but has some complex
characteristics to it. What I can do is basically translate the byte code to
a basic register form (not doing SSA) with cached stuff. I get rid of
exceptions which are basically just special registers with an exception in
them. The exception register is a third register which is separate from the
others and does not have any form of caching. As for exception handlers they
are just expanded to a bunch of logical instructions. Any instructions which
require exception checks and other things such as null checks can have those
virtual instructions generated so that way each instruction is as simple as
possible. Basically I just expand everything to be as simple as possible so
it is a kind of SSA-light. So I would say that the light stuff should go into
another package to keep it separated from the Java stuff. The code processor
will then just generate a bunch of these light instruction blocks. Then once
all of the light instructions are generated, machine code would be produced
from them.

## 11:14

Although one thing that would potentially be faster and easier to implement
code generation wise but produce slower code would be a straight non-optimized
approach. But the thing is that I keep doing this idea of a route where I just
ignore everything. How about this then, I get all of the byte code processed
and such but I have a generational code generation thing. Basically my first
implementation is going to produce very slow and unoptimized code. I can
always just write something else which produces faster code. As long as I keep
the input and the output the same, I should not really have that much trouble.
The first generation of generated code will be much larger but it will allow
me to experiment with the best way to generate the output code. I do not want
to go into super complex things. So really for this I can remove the basic
blocks and just send the byte code and some other information right into the
processor. One thing though that would probably be a bit benificial though is
to still have that virtual expanded instruction set which provides a more
basic setup of the instructions. This would simplify things a bit anyway. For
processing simplicity it will still be stack based so I do not have to worry
about moving things around and such. At least for the basic generator it will
be a bit naive in its approach.

## 11:21

So an expanded instruction set would be useful as for the most part all the
things processing the instructions will produce the same results anyway. So I
will do the exception expanding, the exception checks, and other things. One
thing though is that I will be doing reference counting. So I will need to
have reference counting instructions performed on objects and such. At least
with a fully expanded method I can pass that along without having the
sub generators completely rewrite how the instructions are handled constantly.
So a correction in the expander will mean correct behavior for the most part.
At least for the very basic translator, it will cache some things but there
will be a basic state reset for backjumps as needed. Locals would be stored in
memory while stack variables would be stored in registers as much as possible.

## 18:00

Ok so `JumpTarget` is not going to have exceptions.
