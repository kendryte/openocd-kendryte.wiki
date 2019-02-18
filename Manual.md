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



