This is an experimental 16-bit RISC-V based ISA which I hope to build hardware to support one day.

More detailed documentation will be linked further down but we will start with an overview of the project goals and current status:

# Goals

First and foremost this is a hobbyist's passion project - like everything I do with electronics or vintage computing, it is done firstly for my own education, experience, and enjoyment, and there's no expectation that it would actually be sensible or useful to anybody in the long term.

That said, while I considered designing an extremely simple CPU that is theoretically usable but not comfortable or practical, I didn't feel I would learn much from that, so I did decide instead to design something that is at least as capable and easy to use as an early-80s microprocessor like the 6502 that I am very familiar with.

Support for at least 64K of address space is a "must have", as are hardware interrupts (though not necessarily NMIs); I envisage it being paired with similar I/O chips to what you'd use with a 6502, i.e. 65C22, 65C51, etc.  Hardware support for multiple processes, paged memory, privileges and protection are possibilities but definitely not requirements.

I still want the hardware to be something I can build in some form - not just something that has to be programmed into an FPGA - and I want it to be practically usable in a breadboard-based computer.  This puts a lot of constraints on the complexity both internally and externally.  Regarding external complexity, it should be similar to that of the 65C02 - i.e. 8-bit data bus, 16-bit address bus, memory-mapped I/O, no GPIO pins.

Internally I am also limiting the bus width to 8 bits to make it relatively practical to build.  This is something that I could relax at some point but it is working quite well how it is, except for some kinds of instruction which require a large number of cycles to complete.

I was not originally planning to use the RISC-V instruction set, and I may eventually diverge from this, but since I am using it now, I want standard RISC-V patterns to work in this system, even if there are a few different constraints and consequently idioms.  In particular the input code that's written by a human should be in standard RV32I syntax, even if the assembler translates it to something a little bit different.

(The use of RISC-V but with 16-bit registers was inspired by a post on the 6502.org forums by mysterymath about his "RISCy-V02" project, which opened my eyes to the potential here - he was also designing a CPU with some similar goals to mine.  I felt though that I wanted to implement something a bit closer to RV32I than mysterymath's, or at least to experiment and explore the options myself for where to diverge from RV32I.)

# Status

The ISA design, Assembler, and Simulator are pretty much complete, fairly well-rounded and very much usable for day-to-day work.

Only M-mode is supported, with just enough CSR functionality to let interrupts and ecalls work.  It's not clear whether there's value in supporting other traps such as alignment exceptions or software traps like division-by-zero.  There's some room to expand the ISA and ABI if necessary.

The OS is minimal but handles system startup and asynchronous input buffering through interrupts, which is about all that's needed at the moment.  Real hardware would also require asynchronous buffered output.

The library code already covers a lot of the most common operations needed in applications, such as memory allocation, higher-level I/O, memory and string handling, and arithmetic operations like multiply and divide which are not supported in hardware.  This makes writing application code increasingly comfortable, and most library functions follow the standard C API.

The hardware implementation has also been designed at a high level alongside the ISA's development to ensure the right compromises were made.  This includes a blockout structure, internal buses and control signals, and the Simulator runs representative Microcode based on these control signals, ensuring that the ISA operations can be encoded as instructions and will be possible to execute with a reasonably simple hardware implementation.

A smart person who knows about VHDL could certainly make this all work in a small FPGA, but I don't know these things.  Most of the hardware is designed to be implementable with GALs, CPLDs, or 74-series TTL devices.

# Documentation
* GF-RV16 ISA
  * Differences from RV-32I
  * Instruction Set
  * Instruction Encoding
  * Limitations and workarounds
* Tools
  * Assembler
  * Simulator
  * Analysis
* Software
  * Applications
    * dc
  * Test programs
  * Library code
    * OS - initialisation, interrupt handling, input buffering
    * Output - putchar, puts, printimm, printnum, printhex8, printhex16, printnl
    * Input - getchar, gets
    * Memory allocation - malloc, free, heapdump, memstats, visualiseheap
    * Memory ops - memset, memsetb, memcpy, memcmp
    * String ops - strlen, strchr, strcpy, strncpy, strcat, strrev, strdup
    * Maths - mul16, div
    * Miscellaneous - random
* Hardware
  * Block diagram
  * Microcode
