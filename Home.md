This is an experimental 16-bit RISC-V based ISA which I hope to build hardware to support one day.  High level specifications:

* 8 x 16-bit registers
* 8-bit memory interface, 64K address space
* 16-bit instruction encoding based on RV32I

More detailed documentation will be linked further down but we will start with an overview of the project goals and current status

# [Goals](Goals)

* Design and build a simple but usable CPU with comparable capability to early 80s MPUs like the 6502

* Keep internal and external complexity low - 8-bit data buses, 16-bit address bus - to make it more likely I can actually build it

* Stay close to RV32I - standard RISC-V patterns should work, and the user should write standard-looking RISC-V assembly code

# [Status](Status)

* The ISA design, Assembler, and Simulator are pretty much complete, fairly well-rounded and very much usable for day-to-day work.

* There's a small OS and growing collection of C-like library code to support application development.  This is already enough to make writing application code increasingly comfortable.

* The hardware implementation has also been designed at a high level including a blockout structure, internal buses and control signals, aiming to be implementable with GALs, CPLDs, and/or 74-series TTL devices.

# [Documentation](Documentation)
* [GF-RV16 ISA](Documentation---GF-RV16-ISA)
  * Differences from RV32I
  * Instruction Set
  * Instruction Encoding
  * Limitations and workarounds
* Tools
  * [Assembler](Tools---Assembler)
  * [Simulator](Tools---Simulator)
  * Analysis
* Software
  * Applications
    * dc
  * Test programs
  * [Library code](Documentation---Library-code)
    * OS - initialisation, interrupt handling, input buffering
    * Output - putchar, puts, printimm, printnum, printhex8, printhex16, printnl
    * Input - getchar, gets
    * Memory allocation - malloc, free, heapdump, memstats, visualiseheap
    * Memory ops - memset, memsetb, memcpy, memcmp
    * String ops - strlen, strchr, strcpy, strncpy, strcat, strrev, strdup
    * Maths - mul16, div
    * Miscellaneous - random
* [Hardware](Hardware-Design)
  * Block diagram
  * Microcode
