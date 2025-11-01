This is an experimental 16-bit RISC-V based ISA which I hope to build hardware to support one day.

High level specifications:

* 8 general-purpose 16-bit registers
* 8-bit memory interface, with 64K address space
* 16-bit instruction encoding based on RV32I

More detailed documentation can be found further down this page.

# Web-based Simulator

You can try out the Simulator in your web browser: https://gfoot.github.io/gf-rv16/

The interface there allows you to edit some sample code, assemble it, and run it in the simulator with a visualisation of the register and memory states.  It supports breakpoints, single-stepping by instruction or by CPU cycle, and has speed controls so you can run it quickly to check results, or slowly to better see what it is doing.

# Goals

* Design and build a simple but usable CPU with comparable capability to early 80s MPUs like the 6502

* Keep internal and external complexity low - 8-bit data buses, 16-bit address bus - to make it more likely I can actually build it

* Stay close to RV32I - standard RISC-V patterns should work, and the user should write standard-looking RISC-V assembly code

More details at [Goals](Goals)

# Status

* The ISA design, Assembler, and Simulator are pretty much complete, fairly well-rounded and very much usable for day-to-day work.

* There's a small OS and growing collection of C-like library code to support application development.  This is already enough to make writing application code increasingly comfortable.

* The hardware implementation has also been designed at a high level including a blockout structure, internal buses and control signals, aiming to be implementable with GALs, CPLDs, and/or 74-series TTL devices.

More details at [Status](Status)

# Documentation
* Architecture
  * [ISA](Documentation-‐-GF‐RV16-ISA) - Instruction Set, Limitations and Workarounds, Differences from RV32I
  * [ABI](Documentation-‐-ABI) - Calling Conventions, Interrupts, etc
  * [Instruction Encoding](Instruction-Encoding)
* Tools
  * [Assembler](Tools-‐-Assembler)
  * [Simulator](Tools-‐-Simulator)
  * Analysis - TODO
* Software
  * [Operating System](Documentation-‐-OS)
  * [Runtime Library](Documentation-‐-Runtime-Library)
  * Applications
    * dc
  * Test programs
* [Hardware](Hardware-Design) - Block Diagram, Microcode, etc
