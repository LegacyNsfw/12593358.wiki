Things to help make sense of other things.

### Entry Points

When the CPU powers up, initializes the stack pointer with the value stored in the first four bytes of memory (0xFFCE00 in this case), and then it initializes the instruction pointer with the value in the next four bytes (0x440 in this case). So, go to address 0x440 in IDA and press 'c' to mark that as code. This will disassemble a couple kilobytes.

The start of the operating system flash block is also an entry point, so go to 0x20000 and press 'c' there too.

### Table Lookups

The values used to look up cells in curve-tables and surface-tables are not the raw values that are used for other calculations. Instead those values are scaled into two-byte fixed-point numbers where the integer portion of the number identifies the index into a table, and the fractional portion is used to iterpolate between cells. 

It's a bit tricky to understand but have a look at the documentation for the Motorola 68000 tblun and tublsn instructions to see how they get used (those are the "table lookup unsigned" and "table lookup signed" instructions, respectively).

So, when you find code that is doing a table lookup, and you know the X and Y values are, for example, RPM and load... label those RpmIndex and LoadIndex. Then look for the code that sets those values. The inputs to that code will probably the actual RPM and load values.

Also note that a lot of table lookups are done in small functions. After you label the tables themselves, look for code that references the tables and then does a JSR to a small function with a couple of tblun or tlbsn instructions. I named those TableLookupUnsigned and TableLookupSigned. The more stuff you name, the more you'll see names (rather than just hex addresses) when you're looking in other parts of the code.

