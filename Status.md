The ISA design, Assembler, and Simulator are pretty much complete, fairly well-rounded and very much usable for day-to-day work.

Only M-mode is supported, with just enough CSR functionality to let interrupts and ecalls work.  It's not clear whether there's value in supporting other traps such as alignment exceptions or software traps like division-by-zero.  There's some room to expand the ISA and ABI if necessary.

The OS is minimal but handles system startup and asynchronous input buffering through interrupts, which is about all that's needed at the moment.  Real hardware would also require asynchronous buffered output.

The library code already covers a lot of the most common operations needed in applications, such as memory allocation, higher-level I/O, memory and string handling, and arithmetic operations like multiply and divide which are not supported in hardware.  This makes writing application code increasingly comfortable, and most library functions follow the standard C API.

The hardware implementation has also been designed at a high level alongside the ISA's development to ensure the right compromises were made.  This includes a blockout structure, internal buses and control signals, and the Simulator runs representative Microcode based on these control signals, ensuring that the ISA operations can be encoded as instructions and will be possible to execute with a reasonably simple hardware implementation.

A smart person who knows about VHDL could certainly make this all work in a small FPGA, but I don't know these things.  Most of the hardware is designed to be implementable with GALs, CPLDs, or 74-series TTL devices.