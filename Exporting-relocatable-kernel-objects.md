Exporting relocatable kernel objects
------------------------------------

_(plugin version v21.1 or newer required)_

Kernel modules can be exported as objects files (`.o`), those files can be used as input for the linker.
The use-cases are for example:

- Debugging uOFW modules.
- Testing partial implementations of uOFW modules.
- Reusing parts of the module in other programs or libraries.

This exporter is optimized for those first two use cases. It recreates a symbol table where:

- implementation functions are exported as weak symbols.
- library functions and specific global variables are exported as global symbols.

Thanks to weak symbols if you link this output file with an existing uOFW module then it allows for a new debugging method.
You can simply comment out or rename any uOFW function to automatically use the original implementation instead.
Similarly, if the uOFW module implementation is not yet complete then linker will use symbols from the
original implementation.

As this is rather experimental there might be bugs or unhandled cases in the exporter, please report them.

This feature was inspired by the [ghidra-delinker-extension](https://github.com/boricj/ghidra-delinker-extension).

# Getting started

There are some important things to know about which highly affect the output:

- All functions should be defined and have proper names, the function name is used as an output symbol name.
  If linking with uOFW then imported function names must match what is already defined in uOFW.
- Names of global data symbols should start with `g_`. Program linking with the resulting output object must provide 
  definition of such globals.
- For now the exporter uses simple check to detect imported functions (instead of actually reading the import tables).
  If a function is incorrectly assumed as a library stub you can add `IMPLEMTANTION` tag to it to override this check
  - The current check just looks for `jr ra / nop` instruction and assumes such function is a library stub.
  - To add the tag use `Window` -> `Function Tags` panel.
- To exclude function from processing add `IGNORED` tag, this can be useful for unused, imported functions. Use with caution
  as this can lead to errors about missing functions if the tag is added to a function which is actually referenced in some way.
- Functions using imported variables from other modules currently can't be handled. They will be exported but will crash if 
  called during runtime.

To export module select `File` -> `Export program...` and chose `Relocatable PSP kernel object` format. In options,
you can specify name regex for global data symbols. The default regex will match symbols starting with the `g_` prefix.

After exporting check the log output for warnings or errors, if the export was successful you can now link output file
with other object files. Export will most likely fail on the first try if the Ghidra's data is incomplete,
see the section below for resolving warning and errors.

You can use `psp-readelf -a output.o` or `psp-objdump -x output.o` to inspect the output file.
It's particularly worth looking at the symbol table output from `psp-readelf`, that directly tells you what
your program needs to provide (global symbols) and what functions are available (weak symbols).

# Understanding log messages

The exporter will produce log messages which will be helpful for debugging. Here is an overview of them:

- `This file doesn't appear to be a PSP kernel module`
  - The exporter can only handle modules which have exactly 3 program headers and the last 
    header must contain type B relocations. This should be true for all 6.60 FW modules but other versions are untested.
- `Could not find function for HI relocation at address XXXX, is the function defined?`
  - Functions using HI/LO relocations must be defined. To fix you must define the function.
    - `Found code from operand reference` bookmark created during analysis can be useful for finding functions which were not
      automatically created.
    - Sometimes you might need to disassemble the instructions Ghidra's analysis missed and recreate functions.
- `Could not find instruction for JAL relocation at address XXXX, is the code disassembled there?`
    - There is some not fully disassembled code in the module, disassemble code at specified addresses (and preferably create
      missing functions). 
- `No symbol at address XXXX. Relocation type X, relocation at address XXXX`
  - No symbol defined at the specified address. To fix simply define the data type or function. Note that:
    - You can ignore this warning if you know the symbol should remain as local.
    - Ghidra doesn't always create symbols for discovered references, sometimes to fix this it's enough to give
      non-default name for the label.
    - It might be better to start with looking at warnings for type 6 (`R_MIPS_LO16`) relocations as they will
      indicate data used by code.
    - The symbol might start earlier than the logged address (e.g. if it's relocation to a specific struct field)
    - Label must have primary flag checked, in general the exporter only looks at primary labels.
- `Unknown symbol for JAL relocation at address XXXX, is the target function defined?`
  - Target function of the `jal` at specified address is not defined, to fix define the target function.
- `Symbol XXXX occurs multiple times in the symbol table`
  - There are duplicate symbols in the export, rename duplicates to avoid issues.
- `Not resolving symbols for R_MIPS_26 relocation at address XXXX`
  - Either: the module is using imported variables, those can't be currently handled as described above,
    or if this relocation refers to a local symbol you can ignore this warning. If the symbol should be global then this is unhandled case,
    please report it.
- Any of those could be unhandled edge case in the exporter, please report it.
  - `There are unaccounted HI relocations at addresses XXXX`
  - `HI relocations at addresses XXXX resolved to multiple addresses`
  - `Could not find low pcode for instruction at XXXX`
  - `Could not find high pcode for instruction at XXXX`
  - `Too complex data flow or unhandled pcode op`
  - `MULTIEQUAL pcode resolved to multiple different addresses`
  - `Varnode XXXX is missing definition`
  - Any other unhandled exceptions (stacktrace will be visible in the main log window, not in the export summary)  
