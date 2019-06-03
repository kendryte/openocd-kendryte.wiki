1. Start OpenOCD

If you have read the [previous section](https://github.com/kendryte/openocd-kendryte/wiki/User's-Guide) carefully, you should know how to start, let's take the debug core 0 as an example:
```
openocd -f kendryte.cfg -m 0
```

2. Connecting to GDB

OpenOCD can communicate with GDB by a socket (TCP/IP):
```
target remote localhost:3333
```
The port number here is set in the configuration file.

3. Sample GDB session startup

```
(gdb) target remote localhost:3333
Remote debugging using localhost:3333
...
(gdb) load
Loading section .vectors, size 0x100 lma 0x20000000
Loading section .text, size 0x5a0 lma 0x20000100
Loading section .data, size 0x18 lma 0x200006a0
Start address 0x2000061c, load size 1720
Transfer rate: 22 KB/sec, 573 bytes/write.
(gdb) c
Continuing.
...
```

To list the available OpenOCD commands type monitor help on the GDB command line.