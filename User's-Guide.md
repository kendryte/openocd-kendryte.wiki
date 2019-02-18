### Command line usage
You can type `openocd -h` to see the command line arguments.
```
--help       | -h       display this help
--version    | -v       display OpenOCD version
--file       | -f       use configuration file <name>
--mode       | -m       set debug core <coreid>
               -m0      debug core 0
               -m1      debug core 1
--search     | -s       dir to search for config files and scripts
--debug      | -d       set debug level to 3
             | -d<n>    set debug level to <level>
--log_output | -l       redirect log output to file <name>
--command    | -c       run <command>
```
There are two required parameters, `-f` and `-m`.

`-f <file_path>`: Specify configuration file.

`-m <coreid>`: Specify the core of the debug.

### Why do you need to specify the core of the debug

This involves the implementation of `openocd` and `GDB`.  For multi-core cpu, if you do not specify a core, the registers that are get and set by GDB may be different. For example, when you want to know the value of `PC`, but OpenOCD does not know which core's `PC` should be returned. So after specifying a core, OpenOCD treats the core as the core of the default interaction. The operations on registers are applied to the core. At the same time, this is also for normal breakpoint debugging, please see the next section for details.

### Breakpoint debugging

Currently, you can only set breakpoints at the code where the core X will run, and use `-mX` when starting OpenOCD (X ∈ 0,1). This involves the principle of breakpoint debugging for GDB.

After setting a breakpoint for the program, OpenOCD will change the memory at the breakpoint to the `ebreak` instruction, and GDB will record the memory address at the breakpoint. When a core runs to the `ebreak` instruction, a signal is generated, GDB captures the signal, and then queries the maintained breakpoint list according to the location of the PC. If such a breakpoint exists, then GDB front-end will display the software interrupt.

Therefore, the core specified when starting OpenOCD should be consistent with the core that will hit the breakpoints. Otherwise, there may be a situation where the core does stop, but the GDB front-end does not know.





