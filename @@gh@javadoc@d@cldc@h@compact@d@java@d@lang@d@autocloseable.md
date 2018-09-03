# java.lang.AutoCloseable
## Description

This interface is used with the classes which are initialized in the
{@code try-with-resources} block, after the entire block has been finished
the {@link #close\()} method is called automatically. This makes it much
simpler to free resources and no longer requires a {@code finally} with a
local variable mess to handle closing of streams.
{@code
try \(FileInputStream fis = new FileInputStream\("foo"))
{
// fis is VISIBLE here.
// Do stuff with file.
}
catch \(IOException ioe)
{
// fis is NOT VISIBLE here.
// Handle exception or rethrow as needed
}
finally
{
// fis is NOT VISIBLE here.
// Other things to do regardless of success or an exception.
}
// The variable fis is NOT VISIBLE here and when this point of code has
// been reached, fis.close\() would have been called.
}
## Fields
## Methods
## Inheritance
