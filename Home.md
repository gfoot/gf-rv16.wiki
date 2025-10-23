This is an experimental 16-bit RISC-V based ISA which I hope to build hardware to support one day.  High level specifications:

* 8 x 16-bit registers
* 8-bit memory interface, 64K address space
* 16-bit instruction encoding based on RV32I

More detailed documentation will be linked further down but we will start with an overview of the project goals and current status

# Goals

Full details: [Goals](../Goals)

* This is a hobbyist's passion project - it is done for my own education, experience, and enjoyment, and may not be sensible or useful to anybody in the long term

* Design and build a simple but usable CPU with comparable capability to early 80s MPUs like the 6502

* Keep internal and external complexity low - 8-bit data buses, 16-bit address bus - to make it more likely I can actually build it

* Stay close to RV32I - standard RISC-V patterns should work, and the user should write standard-looking RISC-V assembly code

# Status

The ISA design, Assembler, and Simulator are pretty much complete, fairly well-rounded and very much usable for day-to-day work.

Only M-mode is supported, with just enough CSR functionality to let interrupts and ecalls work.  It's not clear whether there's value in supporting other traps such as alignment exceptions or software traps like division-by-zero.  There's some room to expand the ISA and ABI if necessary.

The OS is minimal but handles system startup and asynchronous input buffering through interrupts, which is about all that's needed at the moment.  Real hardware would also require asynchronous buffered output.

The library code already covers a lot of the most common operations needed in applications, such as memory allocation, higher-level I/O, memory and string handling, and arithmetic operations like multiply and divide which are not supported in hardware.  This makes writing application code increasingly comfortable, and most library functions follow the standard C API.

The hardware implementation has also been designed at a high level alongside the ISA's development to ensure the right compromises were made.  This includes a blockout structure, internal buses and control signals, and the Simulator runs representative Microcode based on these control signals, ensuring that the ISA operations can be encoded as instructions and will be possible to execute with a reasonably simple hardware implementation.

A smart person who knows about VHDL could certainly make this all work in a small FPGA, but I don't know these things.  Most of the hardware is designed to be implementable with GALs, CPLDs, or 74-series TTL devices.

# Documentation
* GF-RV16 ISA
  * Differences from RV32I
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
